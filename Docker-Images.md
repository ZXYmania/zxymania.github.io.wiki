# Docker Image
This is a combination of a file system and parameters. It is a recipe on how to create an os and everything it is told that it is needed to do. It is essentially a vm class that can be instantiated multiple times via [containers](#Docker-Container).

# Building Docker Images
You can go into the image and then make commits.
However [dockerfile](https://github.com/ZXYmania/zxymania.github.io/wiki/DockerFile) is a version controlled way of using docker images. It allows you to make builds based on files to make tracking everything you're doing easy.


# Using Docker Images
    docker image build -t {imagename} {local path t image}
            build the docker image
    docker image inspect {imagename}
            See meta data associated with the docker image
    docker image ls
            list all docker images
    docker run -it {imagename}
    docker image rm {imagename}:{imageversion}
    docker image rm -f {imageid}
            removes the specified dockerimage of the declared version
    docker image tag {imagename} {tag}
            adds a tag to the docker image
# Docker Container
A container is an instatation of an [image](#Docker-Image), it is therefore immutable and will be back to it's default state whenever it is recreated.
    docker container logs -f {containername}
            
    docker container stats {containername}


    docker container stop {containername}
            