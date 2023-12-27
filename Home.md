# OpenWhisk deployment on Ubuntu

## Reference
https://github.com/237summit/k8s_core_labs

https://github.com/apache/openwhisk-deploy-kube/blob/master/docs/k8s-diy-ubuntu.md

## Install Docker
```
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
```
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io
```

## Post Docker installation
```
sudo usermod -aG docker ${USER}
su - ${USER}
docker –version
sudo systemctl start docker
```

## Install Kubernetes
MUST off swap
```
sudo swapoff -a
```
```
sudo apt-get update
```
```
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
```
If your Ubuntu version is older than 22.04, create directory
```
sudo mkdir -m 755 /etc/apt/keyrings
```
```
curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.29/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.29/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
```
```
sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
```

```
sudo apt-mark hold kubelet kubeadm kubectl
systemctl start kubelet
systemctl enable kubelet
```

### master node configuration
```
kubeadm init
```
Save the result: `kubeadm join <master node IP>:6443 --token <token> --discovery-token-ca-cert-hash <hash>`

```
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

Create a network-use weaveNet
```
kubectl apply -f https://github.com/weaveworks/weave/releases/download/v2.8.1/weave-daemonset-k8s.yaml
```

Change the node name
```
sudo hostnamectl set-hostname faasr-master
```




## Troubleshooting
### [ERROR CRI]: container runtime is not running
if `kubeadm init` makes this problem, try this:
```
rm /etc/containerd/config.toml
systemctl restart containerd
```

###