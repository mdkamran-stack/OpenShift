# Openshift

## if image cant able to pull registry server then i will verify the token and public key is valid or not .

Openshift insllation using two method
1> IPI method which is automated
2> upi method manual way we have configured on baremetal (physical server only )

***We need 1 bootstrap node so that it act as help to joiner our node***

In production we need atleast 64GB ram & 12 cpu is required 3 Matser node 66 worker node in our infra.  

## OCP inslation on bare metal using UPI method.

***we need one service node it intract with nodes and assigned ip resolve dns asct as Haproxy and provide internet as well to control palne node We have to enable NAT service  cp1 cp2 cp3 can reach internet through service node . 
## if we cant Enble NAt service it will be in private network only it wont download packages from docker reg docker hub 
Add-on services:

1. DHCP : assign ip to nodes (Master & worker & bootstrap ) where we bind mac static ip address assigned 
2. HAProxy: s/w define Loadbalncer req when we have 3 master node.  its set high availablity across control plane.
3. DNS Server: Using for API server resolve, ingress
   all master node and Bootstrap server should resolve properly whic is mentioned on forward zone , ha proxy & ingress controler domain , Oauth record should
   resolve & console service.

***we need web service  so that every m/c gets download from https so that they all node start downloading coreOS form service node.**
***we need two inerface one for internet another one is using to connect my nodes***
5. HTTPD: download ignition file to each nodes which defines routes.

6. Quay.io registry image access.

7. RHEL-9 : Machine : helper Node (service):

   NIC1: Internet
   NIC2: Private Network DHCP ----Master Node /workers/

   Master1: Nic1-Private Network
            Nic2- Internet
   
# if their is two nw interface one for private one for public ping google not working it basically confused the we have use cmd ip route  and we have to set the matrix 

# Project and deployment
## Project & NS
1. We can isolate team resource in the clusters.  
2. we can delegate user RBAC  
3. (cpu memory) Quota & limit.
4. to create new project oc new-project projectname
5. oc delete project project name

## Oc create ns example or oc new-project example both are same  

# Chapter 01
## Rolling update rollingout means updating new version where as rollback means preveious stable version ( Rolling update genrally apply in stateless app
## here we have to define  max surge max unavilable. 
# Recrcreate apply on stateful application like database.
## it will delete 100% & create new pod
   Step1: Service Nodes.

   All master and woker node we have to write RHCOS  

Mine Issue
Jupiter cant open and GUI not working

# Declarative manifest:
oc create deploy test --image=registry.ocp4.example.com:8443/redhattraining/hello-world-nginx:latest --dry-run=server -o yaml > test.yml   (NA dchange your value as per req)

# After starting lab we have excute below command:
# lab start auth-providers
# https://console-openshift-console.apps.ocp4.example.com:6443

# Graphical command "oc whoami --show-console" 

# Graphical user name is admin password redhatocp

## API Resources:
Example
1. Image url
2. replicas
3. ResourcesQuota
4. Scheduling rules
5. Deployment strategy
6. Volume

2>> Replicaset
1. self-healing
2. scalability

3>> Pod: It is the running application process.  

Pod=container  

4>> Service:
1. static IP top of the pod.
2. ProxyIP front of the pod.

5>> Router (Ingress node):
1. ALB
2. HTTP/HTTPS based service expose help

Client --Router ---service ---podIP  




Now we have to start from chapter 1 API resources

# if check new deployment oc rollout history deploy deployment name 
# how to cehck running version  oc describe deployment deployment name |grep -i image 


# below cmd is used to get console
 oc get route -n openshift-console
NAME        HOST/PORT                                             PATH   SERVICES    PORT    TERMINATION          WILDCARD
console     console-openshift-console.apps.king.flahcloud.com            console     https   reencrypt/Redirect   None
downloads   downloads-openshift-console.apps.king.flahcloud.com          downloads   http    edge/Redirect        None
[root@localhost ~]#

***Their is two ways to login ocp cluster 1 password based resides (kubeadmin-password) 2 certificate based resides (kubeconfig) we have to install kubeconfig to .kube/config so that no reuired to refernce kubeconfig file***


## Openshift installation on Bare Metal UPi method in the Air Gapped Environment :

In Air gapped we have to setup Mirror Registries. Is a simple Machine 
**we need 2 interface 1 for internet 2 for to comm our node 

## 6. Interview answer
## Question: What is oc adm release mirror?

Answer:

**"It is an OpenShift administrative command used to copy OpenShift release images from Red Hat's public registry to a private registry. It is mainly used in disconnected environments where OpenShift clusters cannot directly access the internet. It allows clusters to install and upgrade using internally mirrored images."**

**Important for your OpenShift learning: Don't confuse these two operations:**
:**- oc adm release mirror – mirrors OpenShift release payload images.:**
:**- oc image mirror – mirrors individual container images.
Both are useful in disconnected OpenShift environments.**

## To login mirror registry >> podman login mirror.lab


