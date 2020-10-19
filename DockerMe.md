# docker container
### process list in one container
docker container top

### details of one container config
docker container inspect

### performance stats for all containers
docker container stats

## Getting a Shell inside containers
### start new container interactively
docker container run -it {container_name} bash

### run additional command in existing container
docker container exec -it {container_name} bash

## docker networks
docker container run -p
docker container port {container}

### ping
docker container run <stuff> nginx:alpine

### show networks
docker network ls

### inspect a network 
docker network inspect

### create a network
docker network create --driver

### attach a network to container 
docker network connect

### detach a network from container
docker network disconnect

### check docker history
docker image history

### login, logout docker hub
docker login
docker logon

### push image to docker hub
docker image push








