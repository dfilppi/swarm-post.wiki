## Orchestrating Docker 1.12 Swarm With Cloudify

The recent release of Docker 1.12 introduced a highly upgraded version of [Swarm](https://docs.docker.com/engine/swarm/) baked into it.  This new release puts native Docker container orchestration in direct competition with Google's [Kubernetes](http://kubernetes.io), although Swarm doesn't match all of Kubernetes capabilities yet.  The addition of features such as load balanced services, scaling, overlay networking, placement affinity and anti-affinity, security and high availability make for a compelling platform.

### Orchestration Strategy for Docker Swarm

Having container orchestration native to the Docker platform makes the creation of cluster much easier than with Kubernetes.  Swarm has a familiar master/worker architecture, with the capability of high availability for the master.  Swarm uses a [Raft](https://raft.github.io/raft.pdf) implementation for leader election and consensus storage rather than an external provider (e.g. etcd).  It also includes built-in overlay networking.  The integrated nature of Swarm makes the orchestration straightforward.

[[https://github.com/dfilppi/swarm-post/blob/master/swarm.png|alt=swarm arch]]

As with the Cloudify [Kubernetes Cluster Blueprint](https://github.com/cloudify-examples/kubernetes-cluster-blueprint), the main value delivered by the orchestration of Swarm is:

* creating a cluster in an infrastructure neutral way
* auto-healing the cluster when cluster nodes fail
* manual and/or auto-scaling the cluster when arbitrary metrics indicate the need.

Given these goals, the orchestration can be fairly simple because they fall into well worn patterns that Cloudify supports directly.  This initial attempt starts a single manager and an arbitrary number of workers.  The workers depend on the manager.  The workers are outfitted with Diamond metric collectors, and scale and heal policies are defined in the blueprint.  When workers are spun up, the get the security token from the manager and join swarm.  When they are scaled down, the process is reversed.  A load generating image is provided in the form of a Dockerfile to ease validating the scaling behavior, and part of the orchestration is the generation of the image on each worker node.

### Orchestration Details

The blueprint defines two node types corresponding to the different Swarm node roles, manager and worker.  The blueprint targets Openstack, and each of the roles is contained in a corresponding `cloudify.openstack.nodes.Server` type.  The worker host nodes are outfitted with standard Cloudify metric collectors.  The worker nodes are configured to depend on the manager node.  The manager stores its cluster token in runtime properties, which is used later by workers to join the swarm.

[[https://github.com/dfilppi/swarm-post/blob/master/blueprint.png|alt=swarm arch]]
