## ## # Welcome to the guide wiki!

# How to Java on Linux
PPA for installing java is https://launchpad.net/~openjdk-r/+archive/ubuntu/ppa

Install the OpenJDK 8 from a PPA repository:
`sudo add-apt-repository ppa:openjdk-r/ppa`

Update the system package cache and install:
`sudo apt-get update
$ sudo apt-get install openjdk-8-jdk
`

More than one Java version installed on your system use the following command to switch versions:
`sudo update-alternatives --config java`

# VCode
`sudo snap install --classic code`


`curl --noproxy "*" 'http://localhost:9393/tasks/executions' -i -X POST     -d 'name=Batch1-Task1&properties=&arguments='
`

# DB Creation in Postgres
## DB Setup
```
CREATE USER user1 PASSWORD 'admin';
CREATE SCHEMA schema1;
GRANT ALL ON SCHEMA schema1TO user1 ;
```

# Spring BOOT
```
spring.datasource.url=jdbc:postgresql://localhost:5432/postgres?currentSchema=schema1
spring.datasource.username=user1 
spring.datasource.password=admin
spring.datasource.driverClassName=org.postgresql.Driver
spring.datasource.testWhileIdle = true
spring.datasource.validationQuery = SELECT 
```

# Docker 
## Commands
```
Stop              docker stop $(docker ps -a -q)
Remove Container  docker rm $(docker ps -a -q)


```
Most current Linux distributions (RHEL, CentOS, Fedora, Ubuntu 16.04 and higher) use systemd to manage which services start when the system boots.
```
Docker Daemon     sudo systemctl restart docker
                  sudo systemctl daemon-reload
                  sudo systemctl enable docker
To Disable        sudo systemctl disable docker

```

## Compose install
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.24.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```
## Running oracle on linux
[Download from https://hub.docker.com/r/sath89/oracle-xe-11g/ ](https://hub.docker.com/r/sath89/oracle-xe-11g/)
Run with 8080 and 1521 ports opened:

```
docker pull sath89/oracle-xe-11g
docker run -d -p 8080:8080 -p 1521:1521 sath89/oracle-xe-11g

#Run with data on host and reuse it:
docker run -d -p 8080:8080 -p 1521:1521 -v /my/oracle/data:/u01/app/oracle sath89/orac
```

# Git Commands
Cache a password
```git config --global credential.helper 'cache --timeout=3600'
```
# Virtual Box Guest Addition
```
sudo apt update
sudo apt upgrade
sudo apt install build-essential
```
Also Look [howto-installing-gnu-c-compiler-development-environment-on-ubuntu](https://www.cyberciti.biz/faq/howto-installing-gnu-c-compiler-development-environment-on-ubuntu/)

@ ZSH & ﻿Terminator
zsh is an interactive UNIX shell and a powerful command line interpreter for scripting languages, including shell scripting.
```
apt install zsh

# Oh-my-zsh
sh -c "$(curl -fsSL https://raw.githubusercontent.com/robbyrussell/oh-my-zsh/master/tools/install.sh)"
#in case the shell is not changed then first change manually chsh -s /bin/zsh
# Themes are stored in cd ~/.oh-my-zsh/themes/

# Install terminator
sudo apt-get install terminator
```
