# OpenWhisk deployment on Ubuntu

## Reference
https://github.com/237summit/k8s_core_labs

https://github.com/apache/openwhisk-deploy-kube/blob/master/docs/k8s-diy-ubuntu.md

https://github.com/FLARE-forecast/flare-forecast.github.io/wiki/FLARE-OpenWhisk-setup-on-Jetstream2

https://hbayraktar.medium.com/how-to-install-kubernetes-cluster-on-ubuntu-22-04-step-by-step-guide-7dbf7e8f5f99

## Pre-setup
```
```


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
### All nodes
MUST off swap
```
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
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
Install ufw(Uncomplicated Firewall)
```
sudo apt-get update
sudo apt-get install ufw
```


### master node configuration
NOTE: setup should be done as "root" user (sudo su)
Change the node name
```
sudo hostnamectl set-hostname faasr-master
```
```
kubeadm init
```
Save the result: `kubeadm join <master node IP>:6443 --token <token> --discovery-token-ca-cert-hash <hash>`

If you didn't save it, retrieve the token with following command:
```
kubeadm token create --print-join-command
```

```
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

Create a network-use weaveNet
```
kubectl apply -f https://github.com/weaveworks/weave/releases/download/v2.8.1/weave-daemonset-k8s.yaml
```

Set up firewall
```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 6443/tcp
sudo ufw allow 22/tcp
sudo ufw allow http
sudo ufw allow https
sudo ufw allow 31001/tcp
sudo ufw enable
```
Labeling the master node: core
```
kubectl label node <MASTER_NODE_NAME> openwhisk-role=core
```

### worker node configuration
NOTE: setup should be done as "root" user (sudo su)
Change the node name
```
sudo hostnamectl set-hostname faasr-worker<WORKER_NODE_NUMBER>
```
```
kubeadm reset pre-flight checks
```
Paste the kubeadm message from master node:
```
kubeadm join <master node IP>:6443 --token <token> --discovery-token-ca-cert-hash <hash>
```
Set up firewall
```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 6443/tcp
sudo ufw allow 22/tcp
sudo ufw allow http
sudo ufw allow https
sudo ufw allow 31001/tcp
sudo ufw enable
```
Labeling the master node: invoker
```
kubectl label node <WORKER_NODE_NAME> openwhisk-role=invoker
```

## Install Helm: master node
Install snap
```
apt install snapd
```

```
snap install helm --classic
helm repo add openwhisk https://openwhisk.apache.org/charts
helm repo update
```

## Deploy the openwhisk
```
git clone https://github.com/apache/openwhisk-deploy-kube
cd openwhisk-deploy-kube/deploy/kind
vi mycluster.yaml
```

Edit mycluster.yaml: <limits>/<containerPool> configuration can vary. 
```
whisk:
  ingress:
    type: NodePort
    apiHostName: <YOUR_CLUSTER_IP>
    apiHostPort: 31001
    apiHostProto: "https"
  auth:
    system: <YOUR_ROOT_ID: UUID format>:<YOUR_ROOT_PASSWORD>
  limits:
    actions:
      time:
        min: "100ms"
        max: "120m"
        std: "1m"
      memory:
        min: "128m"
        max: "2048m"
        std: "256m"
  containerPool:
    userMemory: "8192m"

nginx:
  httpsNodePort: 31001

k8s:
  persistence:
    enabled: false
```

Deploy the openwhisk
```
helm install owdev openwhisk/openwhisk -n openwhisk --create-namespace -f mycluster.yaml
helm status owdev -n openwhisk
```
STATUS should be "deployed"


## Install wsk cli
```
cd
wget https://github.com/apache/openwhisk-cli/releases/download/1.2.0/OpenWhisk_CLI-1.2.0-linux-amd64.tgz
tar -xzf OpenWhisk_CLI-1.2.0-linux-amd64.tgz
sudo cp wsk /usr/local/bin/
wsk -i
```

## Delete Guest user and create new user
```
kubectl -n openwhisk -ti exec owdev-wskadmin -- wskadmin user delete guest
kubectl -n openwhisk -ti exec owdev-wskadmin -- wskadmin user create <user_name>
```
Take note of the AUTH key that the second wskadmin command shows 

- you will need it to use the cluster! It will look something like:
```
xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx:yyyyyy...yyy
```

## Setup Openwhisk property
```
wsk property set --apihost <YOUR_CLUSTER_IP>:31001
wsk property set --auth xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx:yyyyyy...yyy
```

## Edit and save the example file below as as greeting.js:
```
/**
 * @params is a JSON object with optional fields "name" and "place".
 * @return a JSON object containing the message in a field called "msg".
 */
function main(params) {
  // log the parameters to stdout
  console.log('params:', params);

  // if a value for name is provided, use it else use a default
  var name = params.name || 'stranger';

  // if a value for place is provided, use it else use a default
  var place = params.place || 'somewhere';

  // construct the message using the values for name and place
  return {msg:  'Hello, ' + name + ' from ' + place + '!'};
}
```

Register and invoke it as an action:
```
wsk -i action create greeting greeting.js
wsk -i action invoke /faasr/greeting --result
```


## Terminate openwhisk deployment
```
helm uninstall owdev -n openwhisk
```

## Troubleshooting
### [ERROR CRI]: container runtime is not running
if `kubeadm init` makes this problem, try this:
```
rm /etc/containerd/config.toml
systemctl restart containerd
```

### Connection refuse
1. Check permission: sudo su
2. Restart kubelet: `systemctl restart kubelet`
3. Enter command:
```
sudo -i
swapoff -a
exit
strace -eopenat kubectl version
```

### connect: connection refused. Run 'wsk --help' for usage.
If wsk command makes this problem, check all pods status is "running"
```
kubectl get pods -A -n openwhisk
```

### Kafka, Redis, CouchDB, and zookeeper status is "pending"
Disable "PersistentVolumes" in the mycluster.yaml
```
k8s:
  persistence:
    enabled: false
```

### owdev-install-package status is "error"
TBD: need more
Add "https" api host protocol
```
whisk:
  ingress:
    apiHostProto: "https"
```


