# OpenWhisk deployment on Kubernetes (Ubuntu OS)

## Reference
https://github.com/237summit/k8s_core_labs

https://github.com/apache/openwhisk-deploy-kube/blob/master/docs/k8s-diy-ubuntu.md

https://github.com/FLARE-forecast/flare-forecast.github.io/wiki/FLARE-OpenWhisk-setup-on-Jetstream2

https://hbayraktar.medium.com/how-to-install-kubernetes-cluster-on-ubuntu-22-04-step-by-step-guide-7dbf7e8f5f99

https://github.com/flannel-io/flannel

https://docs.tigera.io/calico/latest/getting-started/kubernetes/quickstart

https://github.com/weaveworks/weave

https://github.com/apache/openwhisk/tree/master/tools/admin

## Pre-setup
Update apt
```
sudo apt update
sudo apt upgrade
```
Disable swap
```
sudo swapoff -a
sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
```
Add kernel parameters
```
sudo tee /etc/modules-load.d/containerd.conf <<EOF
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter
```
Configure kernel parameters for kubernetes
```
sudo tee /etc/sysctl.d/kubernetes.conf <<EOF
net.bridge.bridge-nf-call-ip6tables = 1
net.bridge.bridge-nf-call-iptables = 1
net.ipv4.ip_forward = 1
EOF
```
Reload system
```
sudo sysctl --system
```

## Install Docker/Containerd
```
sudo apt update
sudo apt install apt-transport-https ca-certificates curl software-properties-common
sudo apt install -y curl gnupg2 software-properties-common apt-transport-https ca-certificates
```
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io
```

## Post Docker installation
Configure containerd
```
containerd config default | sudo tee /etc/containerd/config.toml >/dev/null 2>&1
sudo sed -i 's/SystemdCgroup \= false/SystemdCgroup \= true/g' /etc/containerd/config.toml
```
Restart/enable
```
sudo systemctl restart containerd
sudo systemctl enable containerd
```
(optional) Add docker user
```
sudo usermod -aG docker ${USER}
su - ${USER}
docker –version
sudo systemctl start docker
```


## Install Kubernetes
### All nodes
Add repository (Ubuntu 22.04)
```
curl -s https://packages.cloud.google.com/apt/doc/apt-key.gpg | sudo gpg --dearmour -o /etc/apt/trusted.gpg.d/kubernetes-xenial.gpg
sudo apt-add-repository "deb http://apt.kubernetes.io/ kubernetes-xenial main"
```
```
sudo apt-get update
```
```
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
```
Create directory (Ubuntu older than 22.04)
```
sudo mkdir -m 755 /etc/apt/keyrings
```
Install kubelet/kubeadm/kubectl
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
sudo systemctl start kubelet
sudo systemctl enable kubelet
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
sudo kubeadm init
```
Save the result: `kubeadm join <master node IP>:6443 --token <token> --discovery-token-ca-cert-hash <hash>`

If you didn't save it, retrieve the token with following command:
```
sudo kubeadm token create --print-join-command
```

```
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```
You should set CNI to make containers communicate with the node.
Create a network-use weaveNet
```
kubectl apply -f https://github.com/weaveworks/weave/releases/download/v2.8.1/weave-daemonset-k8s.yaml
```
If weaveNet doesn't work, use Calico instead
```
kubectl create -f https://raw.githubusercontent.com/projectcalico/calico/v3.27.0/manifests/tigera-operator.yaml
```
Or Use Flannel
```
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```


Set up firewall
```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 6443/tcp
sudo ufw allow 10250/tcp
sudo ufw allow 10259/tcp
sudo ufw allow 10257/tcp
sudo ufw allow 443/tcp
sudo ufw allow 80/tcp
sudo ufw allow 22/tcp
sudo ufw allow http
sudo ufw allow https
sudo ufw allow 31001/tcp
sudo ufw enable
```
Check rules
```
sudo ufw status numbered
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
sudo kubeadm reset pre-flight checks
```
Paste the kubeadm message from master node:
```
sudo kubeadm join <master node IP>:6443 --token <token> --discovery-token-ca-cert-hash <hash>
```
Set up firewall
```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 6443/tcp
sudo ufw allow 10250/tcp
sudo ufw allow 10259/tcp
sudo ufw allow 10257/tcp
sudo ufw allow 443/tcp
sudo ufw allow 80/tcp
sudo ufw allow 22/tcp
sudo ufw allow http
sudo ufw allow https
sudo ufw allow 31001/tcp
sudo ufw enable
```
Check rules
```
sudo ufw status numbered
```
Labeling the master node: invoker
```
kubectl label node <WORKER_NODE_NAME> openwhisk-role=invoker
```

## Install Helm: master node
Install snap
```
sudo apt install snapd
```

```
sudo snap install helm --classic
sudo helm repo add openwhisk https://openwhisk.apache.org/charts
sudo helm repo update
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
  certificate: # NOTE: certificate is Optional, default is self-signed certificate.
    external: false # true if you are using file from external source.
    cert_file: <YOUR_CRT_FILE>
    key_file: <YOUR_KEY_FILE>
    sslPassword: <YOUR_SSL_PW>

k8s:
  persistence:
    enabled: false
```

Deploy the openwhisk
Deploy with the github source: github is actively managed, it is better to use github repo
```
cp mycluster.yaml ../../
cd ../../
sudo helm install owdev ./helm/openwhisk -n openwhisk --create-namespace -f mycluster.yaml
```
Deploy with helm repo
```
sudo helm install owdev openwhisk/openwhisk -n openwhisk --create-namespace -f mycluster.yaml
```
Check the status
```
sudo helm status owdev -n openwhisk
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

## Managing user by using wskadmin
Create user / NOTE: without "-ns" parameter, namespace will be same as "user_name"

Under the same namespace, you can add new user
```
kubectl -n openwhisk -ti exec owdev-wskadmin -- wskadmin user create <user_name> -ns <name_space>
```
Take note of the AUTH key that the second wskadmin command shows 

- you will need it to use the cluster! It will look something like:
```
xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx:yyyyyy...yyy
```

Delete user
```
kubectl -n openwhisk -ti exec owdev-wskadmin -- wskadmin user delete guest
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
sudo helm uninstall owdev -n openwhisk
kubectl delete pods --all -n openwhisk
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

Find the error source:
```
kubectl get pods -A
kubectl logs <PODS_NAME, something like "owdev-install-package-random_number"> -n openwhisk
```
If its error is

1. error: Package update failed: The connection failed, or timed out. (HTTP status code 400)
```
whisk:
  ingress:
    apiHostProto: "https" #NOTE: check whether this is set to "https"
```

2. node: /lib/x86_64-linux-gnu/libc.so.6: version `GLIBC_2.28' not found (required by node)

This is because openwhisk/ow-utils OS image is based on Ubuntu 18.04, which only supports 'GLIBC_2.27'

There's still no image based on newer than Ubuntu 18.04, we should use our customized image.

We have one image: spark77/openwhisk-utils. Add below lines in your "mycluster.yaml" code
```
utility:
  imageName: "spark77/openwhisk-util"
  imageTag: "1.0.0.1"
```

3. Defaulted container "install-packages" out of: install-packages, wait-for-healthy-invoker (init)

This is because "install-pacakge" container is deployed on the worker nodes, and there's no connection.

Check the port "10250", "10257" and "10259" in the ufw setting.
```
sudo ufw status numbered
```
If no port allowed found, allow ports.
```
sudo ufw allow 10250/tcp
sudo ufw allow 10257/tcp
sudo ufw allow 10259/tcp
sudo ufw enable
```

4. error: Unable to get package 'apimgmt': The supplied authentication is invalid (code 14y9kilBRUg8IEzcgezDhcaz6z4kw8hd)

This is because of nginx certificate error, Check your certificate files

Another reason is that if you don't provide your certificate on the nginx and edit "auth"-"system" in the yaml file, "install-package" will find that "auth"-"system" key is not matching to the certificate provided by openwhisk system. If you don't provide your certificate, you may need to use native "auth"-"system" key

### Helm error
Command 'helm' is available in '/snap/bin/helm'
The command could not be located because '/snap/bin' is not included in the PATH environment variable.
helm: command not found

Try this:
```
export PATH=$PATH:/snap/bin
```