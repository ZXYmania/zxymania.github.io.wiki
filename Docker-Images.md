# Docker Image vs container
This is a combination of a file system and parameters. It rolls up everything you need to run an application. It has no state attached to it and once built is never changed, however images can be rebuilt. An image could be considered a class and a container and instance of that class. Every container is immutable because it is only defined via the image.


# Nuts and bolts what is a docker Image
An image is a serious of files or layers.


# Building Docker Images
You go into the image and then you make commits.
Using dockerfile, this a version control way of using docker images.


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
    docker container logs -f {containername}
            
    docker container stats {containername}


    docker container stop {containername}
            