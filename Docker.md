# Commands

## Installation
Docker stores images and containers in /var/lib/docker. 

`pacman -S docker`

```
systemctl start docker.service
systemctl enable docker.service
```
The first command immediately starts the Docker daemon, and the second command ensures that the daemon will start automatically on bootup.
```
groupadd docker
gpasswd -a user docker [replace user with your username
```
The first command creates a new group called docker, and the second command adds a user to the group. Don’t forget to re-login to apply the changes.

## Basic
```
docker version
docker info
docker search [image name]
docker pull base/archlinux
```

## Run
```
docker run [image name] [command to run]
docker run [container ID]
docker stop [container ID]

docker run -ti busybox:latest
docker run -t -i busybox:10.0
// Run with a specific command to be executed in sh
docker run busybox echo hello world!

// Share Data
docker run -d -P --name test-container -v /home/user/vm-share:/data archlinux

```
### Stats
```
docker stats
docker stats [container ID] [container ID] [container ID]

```
### SSH
 
```
docker run -d -p 2222:22 \
 -v /var/run/docker.sock:/var/run/docker.sock \
 -e CONTAINER=my-container -e AUTH_MECHANISM=noAuth \
 jeroenpeeters/docker-ssh

ssh -p 2222 localhost
```
Also you can use the docker exec command to run a command in a running container. For example: docker exec -it <container> bash


## Process & Images

```
// Show all the containers
docker ps -a 
// Show only running containers
docker ps
// show the last stooped container
docker ps -l

// Show all images
docker images
// Pull image
docker pull nginx:1.10.0

// Start a container
docker start containerid
// Attach to the running container
docker attach containerid
```
## Write
Create a new Image and push
```
docker commit [container ID] [image name]
```

## Delete

```
docker rm [container ID]
docker rm containerid
docker rmi imagename
```

## Flags
```
-it Interactive & attach TTY input
-d  Run in detach mode
--name give a name to container
--restart when container should restart (on-failure,always, unless-stopped)
```

# Postgres
```
sudo docker pull postgres
sudo docker run --name pk2-postgres -e POSTGRES_PASSWORD=admin -d -p 5432:5432 postgres
#this will expose the port to the outside of container and then you can connect from DBeaver

#in case to remove existing one use
docker rm pk2-postgres

#default username is postgres 

#postgres client
docker run -it --rm --link pk2-postgres:postgres postgres psql -h postgres -U postgres
```
