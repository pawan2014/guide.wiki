# GIT
```
git config --global credential.helper 'cache --timeout=3600'
```

# Common commands
Create link 
`sudo ln -s /home/pk/Documents/files mydatafiles`


Screen Recorder
`
sudo apt install simplescreenrecorder

To find out what version of Linux (distro) you are running,

```
cat /etc/*-release

DISTRIB_RELEASE=15
DISTRIB_CODENAME=bionic
DISTRIB_DESCRIPTION="Zorin OS 15.1"
NAME="Zorin OS"
VERSION="15.1"
ID=zorin
ID_LIKE=ubuntu
PRETTY_NAME="Zorin OS 15.1"
VERSION_ID="15"
HOME_URL="https://www.zorinos.com"
SUPPORT_URL="https://www.zorinos.com/help"
BUG_REPORT_URL="https://bugs.launchpad.net/zorin-os"
PRIVACY_POLICY_URL="https://www.zorinos.com/legal/privacy"
VERSION_CODENAME=bionic
UBUNTU_CODENAME=bionic

```
## PhotoGrapht
sudo pacman -S rapid-photo-downloader

# Arch Linux
## Maven
```
sudo pacman -S maven
sudo pacman -Rs maven 
``` 
Set proxy in Manjaro
https://github.com/himanshub16/ProxyMan/releases/tag/v3.1.2


```
sudo pacman -Syu
sudo pacman -Syyu
// Search for the package
pacman -Ss smplayer
// List of packages
pacman -Ql
// install package
sudo pacman -Syu smplayer
// Remove Package
sudo pacman -R smplayer
// Remove the package but let the dependencies instact
sudo pacman -Rsu smplayer
// Verify orphan package
pacman -Qdt
// Remove Orphan
sudo pacman -Rs $(pacman -Qdtq)
// Clear Cache
sudo pacman -Sc
// Clear Cache completely
sudo pacman -Scc
```
File is placed in /etc/pacman.conf

## JQ installation
https://stedolan.github.io/jq/
```
sudo pacman -Syu jq
```

## Error
IN case of error of the protobuf error a dd the below line 
Add IgnorePkg = protobuf to pacman.conf