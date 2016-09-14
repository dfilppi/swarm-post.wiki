## Orchestrating Docker 1.12 Swarm With Cloudify

The recent release of Docker 1.12 introduced a highly upgraded version of [Swarm](https://docs.docker.com/engine/swarm/) baked into it.  This new release puts native Docker container orchestration in direct competition with Google's [Kubernetes](http://kubernetes.io), although Swarm doesn't match all of Kubernetes capabilities yet.  The addition of features such as load balanced services, scaling, overlay networking, placement affinity and anti-affinity, security and high availability make for a compelling platform.

### Orchestration Strategy for Docker Swarm

Having container orchestration native to the Docker platform makes the creation of cluster much easier than with Kubernetes.  Swarm has a familiar master/worker architecture, with the capability of high availability for the master.  Swarm uses a [Raft](https://raft.github.io/raft.pdf) implementation for leader election and consensus storage rather than an external provider (e.g. etcd).  It also includes built-in overlay networking.  The integrated nature of Swarm makes the orchestration straightforward.

<p align=center>
[[https://github.com/dfilppi/swarm-post/blob/master/swarm.png|alt=swarm arch]]
</p>

As with the Cloudify [Kubernetes Cluster Blueprint](https://github.com/cloudify-examples/kubernetes-cluster-blueprint), the main value delivered by the orchestration of Swarm is:

* creating a cluster in an infrastructure neutral way
* auto-healing the cluster when cluster nodes fail
* manual and/or auto-scaling the cluster when arbitrary metrics indicate the need.

Given these goals, the orchestration can be fairly simple because they fall into well worn patterns that Cloudify supports directly.  This initial attempt starts a single manager and an arbitrary number of workers.  The workers depend on the manager.  The workers are outfitted with Diamond metric collectors, and scale and heal policies are defined in the blueprint.  When workers are spun up, the get the security token from the manager and join swarm.  When they are scaled down, the process is reversed.  A load generating image is provided in the form of a Dockerfile to ease validating the scaling behavior, and part of the orchestration is the generation of the image on each worker node.

### Orchestration Details

The blueprint defines two node types corresponding to the different Swarm node roles, manager and worker.  The blueprint targets Openstack, and each of the roles is contained in a corresponding `cloudify.openstack.nodes.Server` type.  The worker host nodes are outfitted with standard Cloudify metric collectors.  The worker nodes are configured to depend on the manager node.  The blueprint assumes that Docker is preinstalled on the image.  While Cloudify could easily automate the install of Docker itself, the process is too time consuming to make sense in an auto-scaling use case.

<p align=center>
[[https://github.com/dfilppi/swarm-post/blob/master/blueprint.png|alt="swarm arch"]]
<br>Blueprint Representation In Cloudify UI<br>
</p>

### The Manager

The manager stores its cluster token in runtime properties, which is used later by workers to join the swarm.  The script that enables this is quite simple and is called as the result of the manager configuration in the blueprint.

```yaml
  manager:
    type: cloudify.nodes.SoftwareComponent
    interfaces:
      cloudify.interfaces.lifecycle:
        start:
          implementation: scripts/start-manager.sh
          inputs:
            process:
              env:
                IP: {get_attribute: [manager_host, ip]}
    relationships:
      - target: manager_host
        type: cloudify.relationships.contained_in
```
Note that the IP of the containing host is passed through the environment to the very minimal configuration/startup required by Docker Swarm.
```bash
sudo docker swarm init --advertise-addr $IP

ctx instance runtime-properties master_token $(sudo docker swarm join-token -q manager)
ctx instance runtime-properties worker_token $(sudo docker swarm join-token -q worker)
```
To initialize a Swarm manager, only the `init` command is needed.  The script then stores away the access tokens for future reference in the node runtime properties.

### The Worker

The worker configuration is likewise simple and depends on the existence of the manager.  A first step, to support easy demonstration of scaling, but which could also be used as a pattern for loading arbitrary images, is to put the "stress" image on each worker.  The blueprint indicates this for the worker node as follows:

```yaml
  worker:
    type: cloudify.nodes.SoftwareComponent
    interfaces:
      cloudify.interfaces.lifecycle:
        configure: scripts/configure-worker.sh
   ......
```
The configure-worker script uploads an archive from the blueprint that contains a Dockerfile and supporting artifacts, and builds it:

```bash
# create image for generating cpu load
ctx download-resource containers/stress.tgz /tmp/stress.tgz
cd /tmp
tar xzf /tmp/stress.tgz
cd /tmp/stress
sudo docker build -t stress:latest .
```

The next step is to actually start the worker and join the swarm.  This is facilitated by Cloudify intrinsic functions that put required deployment info into the environment of the `start-worker.sh` script:

```yaml
        start:
          implementation: scripts/start-worker.sh
          inputs:
            process:
              env:
                IP: {get_attribute: [worker_host, ip]}
                MASTERIP: {get_attribute: [manager_host, ip]}
                TOKEN: {get_attribute: [manager, worker_token]}
```

`start-worker.sh` then can run the very simple `join` command from Docker to join the cluster:

```bash
sudo docker swarm join --advertise-addr $IP --token $TOKEN $MASTERIP
```

### Scaling and Healing

Worker nodes are installed with standard 