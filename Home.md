# Collection of common commands
Below are few common used commands for java, linux, docker etc.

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
For Arch Linux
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
Arch Linux Installation
pacman -S docker

The lsb_release -cs sub-command below returns the name of your Ubuntu distribution, such as xenial. Sometimes, in a distribution like Linux Mint, you might need to change $(lsb_release -cs) to your parent Ubuntu distribution. For example, if you are using Linux Mint Tessa, you could use bionic

To know which distro is the current linux system run `lsb_release -cs`
it will show bionic/ or artful/ bionic/ cosmic/ disco/ trusty/ xenial/ yakkety/ zesty/


```
Stop              docker stop $(docker ps -a -q)
Remove Container  docker rm $(docker ps -a -q)
Remove all exited containers  docker rm $(docker ps -a -f status=exited -q)


```
Most current Linux distributions (RHEL, CentOS, Fedora, Ubuntu 16.04 and higher) use systemd to manage which services start when the system boots.
```
Docker Daemon     sudo systemctl restart docker
                  sudo systemctl daemon-reload
                  sudo systemctl enable docker
To Disable        sudo systemctl disable docker

```

## Docker Behind Proxy
sudo mkdir -p /etc/systemd/system/docker.service.d
Create a file called /etc/systemd/system/docker.service.d/http-proxy.conf that adds the HTTP_PROXY environment variable:

Always run this to avoid putting sudo eveythime in from of the command
`sudo usermod -aG docker $(whoami)`
```
[Service]
Environment="HTTP_PROXY=http://proxyname:80/" "NO_PROXY=localhost,127.0.0.1"
```
## Create the certificate
```
openssl x509 -in mycert.crt -out mycert.pem -outform PEM
#Copy CA cert to /usr/local/share/ca-certificates
sudo dpkg-reconfigure ca-certificates
sudo systemctl daemon-reload
sudo systemctl restart docker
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
apt-get install build-essential module-assistant linux-headers-$(uname -r)

#Once linux is installed , to allow the shared folder accessible execute the following comma
sudo usermod -aG vboxsf <username>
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

## Bash RC
Below are the shortcuts command for running the basic commands
```
alias mc='mvnrun clean $@'
alias mci='mvnrun clean install -DskipTests'
alias msbr='mvnrun spring-boot:run $@'
alias msbrl='msbr -Dspring.profiles.active=local'

below are git shortcuts

alias ga='git add '
alias gb='git branch '
alias gc='git commit'
alias gd='git diff'
alias go='git checkout '
alias gk='gitk --all&'
alias gx='gitx --all'
alias got='git '
alias get='git '
alias gp='git pull'
alias gcom='git checkout master'
alias glg='git log --graph --oneline --decorate --all'
alias gl='git log'
alias gld='git log --pretty=format:"%h %ad %an %s" --date=short --all'
alias gm='git merge --no-ff'
```

# Neo4J
```
docker pull neo4j
docker run  --publish=7474:7474 --publish=7687:7687 --volume=$HOME/neo4j/data:/data neo4j
#By default, this requires you to login with neo4j/neo4j and change the password. You can, for development purposes, disable authentication by passing --env=NEO4J_AUTH=none to docker run.
http://localhost:7474
```

# CRT to PEM
```
openssl x509 -in GEExternalRootCA2.1.crt -out GEExternalRootCA2.pem -outform PEM
```
# Rabit MQ
```
docker run -d --hostname my-rabbit --name some-rabbit -p 4369:4369 -p 5671:5671 -p 5672:5672 -p 15672:15672 rabbitmq
docker exec some-rabbit rabbitmq-plugins enable rabbitmq_management
#default username password is guest  at http://localhost:15672/#/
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

# Maven Installation
```
sudo apt-get install maven
sudo apt-get install default-jdk
```
Installing a jar file into the maven repo

```
mvn install:install-file -Dfile={Path/to/your/ojdbc7.jar} -DgroupId=com.oracle -DartifactId=ojdbc7 -Dversion=12.1.0 -Dpackaging=jar
mvn install:install-file -Dfile={Path/to/your/ojdbc6.jar} -DgroupId=com.oracle -DartifactId=ojdbc6 -Dversion=11.2.0 -Dpackaging=jar
```

update-alternatives: using /usr/share/maven/bin/mvn to provide /usr/bin/mvn (mvn) in auto mode


# Node JS
```
sudo apt-get install nodejs
sudo apt-get install npm
sudo ln -s "$(which nodejs)" /usr/bin/node
```
Other way to install the latest version. Unzip the binary archive in /usr/lib/nodejs

```
sudo mkdir /usr/lib/nodejs
sudo tar -xJvf node-v8.9.4-linux-x64.tar.xz -C /usr/lib/nodejs
sudo mv /usr/lib/nodejs/node-v8.9.4-linux-x64 /usr/lib/nodejs/node-v8.9.4
```
Set the environment variable ~/.profile, add below to the end
```
export NODEJS_HOME=/usr/lib/nodejs/node-v8.9.4 export PATH=$NODEJS_HOME/bin:$PATH
```

Refresh profile
. ~/.profile

```
#Test installation
$ node -v
$ npm version
```

To remove
```
sudo apt-get purge nodejs  or
sudo apt-get purge --auto-remove nodejs
```

If getting EACCES: permission denied, access then do chown
```
sudo chown -R $USER /usr/lib/nodejs/node-v8.11.1-linux-x64
```

# Rabbit
```
docker pull rabbitmq
docker run -d --hostname my-rabbit --name some-rabbit -p 4369:4369 -p 5671:5671 -p 5672:5672 -p 15672:15672 rabbitmq
docker exec some-rabbit rabbitmq-plugins enable rabbitmq_management
```