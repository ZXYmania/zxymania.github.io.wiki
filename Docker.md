Docker is a system for making and running containers. This allows you to have a fresh environment run some code for testing.


Tools in Docker
* [Docker Image](https://github.com/ZXYmania/zxymania.github.io/wiki/Docker-Images)
* [Docker Container](https://github.com/ZXYmania/zxymania.github.io/wiki/Docker-Images#Docker-Container)
* [Docker Volumes](https://github.com/ZXYmania/zxymania.github.io/wiki/Docker-Volumes)
* [Docker Network](https://github.com/ZXYmania/zxymania.github.io/wiki/Docker-Networking)
These tools can all be created, destoryed and will be stored by docker


Virtual Machines are a self contained machine contained into a single file. 
Type 1 is a direct link to the infrastructure (Hyper-v)
Type 2: Runs as an app on the host os (VMWare)


Layers of a virtual machine
* Infrastructure
* Host operating system
* hypervisor
* Guest os
* bins\libs
* application
Docker Containers
* Infrastructure
* Host operating system
* Docker Daemon
* bins/libs
* application
Dockers are best suited to isolating applications.