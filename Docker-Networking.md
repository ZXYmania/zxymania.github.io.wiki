Docker containers can only see dockers on the same network as it
The command to change the network -p {portnumber}:{portnumber}
Docker network ls shows all networks that are active
If you configure your own docker network docker will create it's own dns
docker network create -driver bridge firstnetwork
                            The bridge driver is for containers used by the same host
                            Use the overlay driver for multihost connections
use the flag --net {networkname} 
    to assign the container to a docker network 