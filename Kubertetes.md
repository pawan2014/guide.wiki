
## Minikube
### Installation
```
sudo pacman -Sy libvirt qemu ebtables dnsmasq
sudo usermod -a -G libvirt $(whoami)
newgrp libvirt
sudo systemctl start libvirtd.service
sudo systemctl enable libvirtd.service
 
sudo systemctl start virtlogd.service
sudo systemctl enable virtlogd.service

sudo pacman -Sy docker-machine
yay -Sy docker-machine-driver-kvm2
yay -Sy minikube-bin kubectl-bin
```


```
curl -Lo minikube https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64 \
  && chmod +x minikube
sudo mkdir -p /usr/local/bin/
sudo install minikube /usr/local/bin/


// Arch linux 
KVM and dnsmasq.

sudo pacman -Sy libvirt qemu ebtables dnsmasq
sudo usermod -a -G libvirt $(whoami)
newgrp libvirt

sudo systemctl start libvirtd.service
sudo systemctl enable libvirtd.service
 
sudo systemctl start virtlogd.service
sudo systemctl enable virtlogd.service

sudo pacman -Sy docker-machine
// Install using the UI
yaourt -Sy docker-machine-driver-kvm2


minikube start --vm-driver kvm2
```

### Install Yay Instead Yaourt
```
sudo pacman -S git
$ git clone https://aur.archlinux.org/yay.git
$ cd yay
$ makepkg -si

yay -S <package-name-here>
```

https://dev.to/setevoy/kubernetes-running-minikube-on-arch-linux-ne2
https://www.howtoforge.com/learning-kubernetes-locally-via-minikube-on-linux-manjaro-archlinux/