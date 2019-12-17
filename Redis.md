# Installation

```
docker pull redis
#install the tools to be able to execute the cli commands
sudo apt-get install redis-tools
docker run --name myredis -d -p 6379:6379 redis
```