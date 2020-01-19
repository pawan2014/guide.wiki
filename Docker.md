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
Note Ctrl+P Ctrl+Q let the container running but detach the terminal
```
docker version
docker info
docker search [image name]
docker pull base/archlinux
```

## Run & Start
```
docker run [image name] [command to run]
docker run [container ID]
docker stop [container ID]

docker run -ti busybox:latest
docker run -t -i busybox:10.0
// Run with a specific command to be executed in sh
docker run busybox echo hello world!

docker start [options] CONTAINER
  -a, --attach        # attach stdout/err
  -i, --interactive   # attach stdin



// Share Data
docker run -d -P --name test-container -v /home/user/vm-share:/data archlinux

```
### Execute
```
docker exec [options] CONTAINER COMMAND
-d, --detach        # run in background
-i, --interactive   # stdin
-t, --tty           # interactive
docker exec 649ddf7da002 echo SAM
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

docker kill $ID
export CONTAINER_ID = $(docker container ls | grep mycontainer| awk '{print $1}')
echo $CONTAINER_ID 
```
## logs
```
docker container logs --tail 5 quotes 
docker container logs --tail 5 --follow quotes 
```
## Write
Create a new Image and push
```
docker commit [container ID] [image name]
```

## Delete & Clean

```
docker rm [container ID]
docker rm containerid
docker rmi imagename

// Cleans up dangling images, containers, volumes,
docker system prune
// Additionally remove any stopped containers and all unused images (not just dangling images)
docker system prune -a

//Stop all running containers
docker stop $(docker ps -a -q)

//Delete stopped containers
docker container prune

//Delete all the volumes
docker volume prune
```

## Flags
```
   -d  Run in detach mode
      --restart when container should restart (on-failure,always, unless-stopped)
  -a, --attach                attach stdout/err
  -i, --interactive           attach stdin (interactive)
  -t, --tty                   pseudo-tty
      --name NAME             name your image
  -p, --publish 5000:5000     port map
      --expose 5432           expose a port to linked containers
  -P, --publish-all           publish all ports
      --link container:alias  linking
  -v, --volume `pwd`:/app     mount (absolute paths needed)
  -e, --env NAME=hello        env vars

```
## Image Creation Process
Create a image from alpine , install the ping and then commit to a new version. See the history and diff from base image

```
docker build -f src/main/docker/Dockerfile.native -t quarkus-quickstart/quickstart .

docker container run -it --name mynewv1 alpine /bin/sh
apk update && apk add iputils
docker container ls -a | grep sample
docker container diff mynewv1
docker container commit mynewv1 mynew-alpine
docker image ls
docker image history mynew-alpine
```




## DockerFile

### Deifne Labels
```
LABEL label1="value1" \
label2="value2" \
lable3="value3"

LABEL version="Service v1.0"
```

### Copy
```
COPY <src>... <dest>
// copy and create file
COPY file* tmp/output/
// Copy content of folder 1
COPY folder1 folder1/
```
### Add 
Source can be folders,file a  local .tar file or even a URL. tar file is unziped into the target directory
```
ADD <src>... <dest>

```

### Define the working directory. 
if directory doesnot exit it will be created and change to. in docker file you can change to new directory

```
WORKDIR output
```
### Env
While building image passing paramater to --env can overwrite the value. Note ENVs persist into running containers

```
ENV <key>=<value>
ENV 
```
### Volume
```
VOLUME ["/tempdaya"]
VOLUME /var/postdb /var/out/temp

```
### RUN
You can execute any command in the container. two way one in exec format 2nd as you would type in terminal
```
RUN echo "hello world" > /temp/greeting.txt
RUN ["/bin/bash", "-c", "echo my first run> /temp/greeting.txt"]
```
### CMD
What should be the default action taken you run a container. the command that will be executed on the launch. Command itself can be overidden when running as container 
```
CMD command p1 p1
CMD ls -a

```
### ENTRYPOINT
enterpoint works like CMD but it will not allow to overrise the command  when running container.
```
ENTRYPOINT ["ab"]

//you can then run 
docker run ab http://xyz.com/

// CMD can be used to pass on the parameter to the cammnd executed by enterypoint

ENTRYPOINT ["nginx"]
CMD ["-g", "daemon off;"]
```

### Expose
```
EXPOSE <port> [<port>/<protocol>...]
```
### Data Sharing
Share data using the  Volumne mount type. can create a volume explicitly using the docker volume create. volume, it is stored within a directory on the Docker host.
Back up, restore, or migrate data easily from one docker host to another
```
docker volume
docker volume create pf-volume

// check the mount point
docker volume inspect pf-volume -f "{{json .Mountpoint}}"
docker volume inspect pf-volume
docker volume rm pf-volume

docker run -d --name devtest -v myvol2:/app nginx:latest
docker run -d --name=nginxtest -v nginx-vol:/usr/share/nginx/html nginx:latest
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
