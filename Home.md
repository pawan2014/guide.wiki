Welcome to the guide wiki!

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
## Compose install
```
sudo curl -L "https://github.com/docker/compose/releases/download/1.24.1/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
docker-compose --version
```
