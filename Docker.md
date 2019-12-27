# Commands

Installation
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

```
docker version
docker info
docker pull base/archlinux
docker search [image name]

docker run [image name] [command to run]
docker run [container ID]
docker stop [container ID]

docker ps
docker commit [container ID] [image name]
docker rm [container ID]

docker stats
docker stats [container ID] [container ID] [container ID]
// Share Data
docker run -d -P --name test-container -v /home/user/vm-share:/data archlinux
docker attach [container ID]
```
SSH 
```
docker run -d -p 2222:22 \
 -v /var/run/docker.sock:/var/run/docker.sock \
 -e CONTAINER=my-container -e AUTH_MECHANISM=noAuth \
 jeroenpeeters/docker-ssh

ssh -p 2222 localhost
```
Also you can use the docker exec command to run a command in a running container. For example:
# docker exec -it <container> bash