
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

k -n kube-system  create serviceaccount tiller
k create clusterrolebinding tiller --clusterrole cluster-admin --serviceaccount=kube-system:tiller
```

HELM Installation
```
PostgreSQL can be accessed via port 5432 on the following DNS name from within your cluster:

    postgresql-1579398542.default.svc.cluster.local - Read/Write connection

To get the password for "postgres" run:

    export POSTGRES_PASSWORD=$(kubectl get secret --namespace default postgresql-1579398542 -o jsonpath="{.data.postgresql-password}" | base64 --decode)

To connect to your database run the following command:

    kubectl run postgresql-1579398542-client --rm --tty -i --restart='Never' --namespace default --image docker.io/bitnami/postgresql:11.6.0-debian-9-r48 --env="PGPASSWORD=$POSTGRES_PASSWORD" --command -- psql --host postgresql-1579398542 -U postgres -d postgres -p 5432



To connect to your database from outside the cluster execute the following commands:

    kubectl port-forward --namespace default svc/postgresql-1579398542 5432:5432 &
    PGPASSWORD="$POSTGRES_PASSWORD" psql --host 127.0.0.1 -U postgres -d postgres -p 5432
```
