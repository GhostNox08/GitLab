> [Learning](../README.md)>Docker

# ![Docker Logo](../logo/dockerLogo.png) Docker

Docker is by far the most popular implementation of container specifications by  CNCF (Cloud Native Computing Foundation).
It implements the runtime, the execution engine and orchestration services.


```plantuml
@startuml
package Orchestration{
artifact "SWARM\nManages clusters (swarms) of Docker nodes"
}
@enduml
```
<br>


```plantuml
@startuml
package "Engine/Daemon"{
artifact "Remote API"
artifact "Networking"
artifact "Volumes"
artifact "image mgt"
}
@enduml
```
<br>

```plantuml
@startuml
left to right direction
package Runtime{

artifact "containerd\nHigh-level runtime, talks to runc instances"

artifact "runc\nLow-level runtime (one per running container)"

}
@enduml
```

## Runtime

The *runc* is the low level runtime that initiates and terminates the container execution. It is the interface between the container and the host operating system. Each container in execution has it's own instance of *runc* managing its execution.
The docker *runc* is the reference implementation of the container runtime specification of OCI (Open Container Initiative).

The *containerd* is the high level runtime. It manages the lifecycle of the container, it pulls images from image registries, create network interfaces and manages instances of *runc*. It is an already graduated project from CNCF and is used by Docker and Kubernetes as the container runtime.

A typical docker setup has one *containerd* instance running controlling the instances of *runc* associated to each container in execution.

## Engine/Daemon

In a docker setup the daemon *dockerd* runs on top of *containerd* exposing the Docker remote API, managing images, volummes and network.

## Docker CLI

The docker client (command line) interacts with *dockerd* through the remote API using a Unix socket (local IPC) in /var/run/docker.sock .

## Orchestration

Docker has native support to manage clusters running Docker. Those clusters are called swarms and the native technology is the Docker Swarm.

Docker Swarm is popular but the orchestration standard is Kubernetes.


> [!NOTE]
> Many will ask why there is Docker Compose and Docker Swarm. They serve for different purposes. Docker Swarm manages a cluster of docker nodes and Docker Compose is used to run multiple-containers deployment on the same host in a single command, and is very handfull for development and tests.


# Docker images

A container image is a package that contains everything that is needed to run an application: the application code, application dependencies and the operating system resources.

An application configured to run in a container image demands only an execution environment ready to run container images.

## Image registry

The container images are retrieved (pull) from *image registries*. A very popular *image registry* is Docker Hub.

When we build a container image or pull from a public image registry, the image will be stored locally in the Docker host and can be used to instantiate one or more containers.

The local image registry usually is mounted in */var/lib/docker/<storage-driver\>*

To check the images stored at the local registry run
```bash
docker image ls
```

To retrieve a image from a *image registry* (the default Docker CLI registry is Docker Hub), run the command:

```bash
docker image pull redis:latest
```
In this example we are retrieving a container image from Docker Hub for redis, and the tag is latest.

## Container image structure

A docker image is a stack of read-only layers. Each layer is composed by a set of files.

When we pull a image from the registry, the layered structure is visible, as each layer is retrieved separately.

It is possible to inspect the internal structure of the image using the command:

```bash
docker image inspect redis:latest
```

Another interesting command is the command:

```bash
docker history
```

This command shows the commands used to build the docker image.

Every image is build from a base layer, all others layers are added to this base layer.

The fine control of the layers ir very important as they are shared between different images and the way we stack them allows us to explore caching mechanisms from docker when building them.


# Container

A container is a runtime instance of a container image. The same container image can be used to instantiate several runtime instances.

To create a runtime instance from a container image we use the command *docker container run* passing the image that will be instantiated as parameter.

The following command:

```bash
docker container run -it ubuntu /bin/bash
```
will run the bash in a ubuntu image in iterative mode (connecting to the container shell terminal). The container will be terminated when the application ends (exits).

The container may be executed in daemon mode:

```bash
docker container run <image> -d
```

When running a container it is possible to map host ports to containers ports.

```bash
docker container run -p 80:8080
```

In the preceding command the port 80 from the host is mapped to port 8080 from the container.

To list containers in execution:

```bash
docker container ls
```

To list all containers, including the stopped ones:

```bash
docker container ls -a
```

To stop a given container
```bash
docker container <containerId> stop
```

To remove a container
```bash
docker container <containerId> rm
```

