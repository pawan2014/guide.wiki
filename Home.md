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