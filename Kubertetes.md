
## Minikube
NOTE
> Please note that eval $(minikube docker-env) enables us to interact and build against docker daemon inside the minikube VM. So before building the image run this command and then run the docker build

### Installation KVM and minikube-bin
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
if there is a error " Suggestion: Your host does not support KVM virtualization. Ensure that qemu-kvm is installed, and run 'virt-host-validate' to debug the problem". installed the below
```
sudo pacman -S virt-manager qemu vde2 ebtables dnsmasq bridge-utils openbsd-netcat
sudo systemctl enable libvirtd.service
sudo systemctl start libvirtd.service
```
### Test Installation
```
minikube start --vm-driver kvm2
minikube status
kubectl cluster-info
kubectl get nodes

kubectl get namespace
kubectl create namespace dev

kubectl get pods
kubectl get deployments
kubectl get services
kubectl get ingress
kubectl get nodes

```

## Commands
```
// Appply
kubectl apply -f ./my-manifest.yaml
kubectl apply -f ./dir 
kubectl create deployment nginx --image=nginx 

kubectl delete -n default deployment myhelloworld-v3
kubectl delete -n default service myhelloworld

kubectl run DEPLOYMENTNAME --image=<IMAGE>:latest --port=8080 --image-pull-policy=IfNotPresent
kubectl expose deployment DEPLOYMENTNAME --type=NodePort

```

### Install Yay Instead Yaourt
```
sudo pacman -S git
$ git clone https://aur.archlinux.org/yay.git
$ cd yay
$ makepkg -si

yay -S <package-name-here>
```

### Error
* run virt-host-validate 
QEMU: Checking for hardware virtualization                                 : FAIL (Only emulated CPUs are available, performance will be significantly limited)


https://dev.to/setevoy/kubernetes-running-minikube-on-arch-linux-ne2
https://www.howtoforge.com/learning-kubernetes-locally-via-minikube-on-linux-manjaro-archlinux/

## Productivity
setup autocomplete in bash into the current shell,
```
source <(kubectl completion bash) #  
echo "source <(kubectl completion bash)" >> ~/.bashrc #

//Shortcut
alias k=kubectl
complete -F __start_kubectl k

```

## HELM
```
$ curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/master/scripts/get-helm-3
$ chmod 700 get_helm.sh
$ ./get_helm.sh
```
