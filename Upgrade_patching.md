# OpenShift cluster lifecycle management, upgrades, and patching

# release.major.minor >> 4.18.3


**While upgrading ocp we should know channel where new feature introduce**
# Upgradation activity take approx 2 hours for  66 nodes cluster 
**we have 3 channel 1> Stable 2> fats 3> candidate channel**
# in EUS Extended update support having 18 months supports for a version 

**candidates: development machine** 

**Fast : probaly use for Testing**

**Stable is LTS support like yearly this is for prod release**

# Before starting upgradation 
1> we have to take ETCD backup in prod 
2> CVO cluster version operators manages lifecycle 

# oc patch clusterversion cersion --type merge -p ("spec" : channel" " stable4.18")

case1 : QUAY.io accessaable 

new version  

3. control plane upgrade first Operator + CoreOS + Machineconfig (crio & kubelet)
4. Worker Nodes: Node1-drain (coreos + kubelet crio)  same as for all the nodes

   # First will upgrade development node we wait and monitor the test env & the prod env  if any thing wrong will connect redhat support and share must gather report with them.
***Upgradation process***
   ## Oc edit clusterversion 
   ## oc get machine health check 

   # Graphical is very easy goto admin tab aselct the version & update   and watch the nodes using 1 oc get nodes 2 watch oc get pod -A 

   ## Df -hT contineously monitor disk space 
   ## cat /etc/os  
   ## oc adm upgrade  
   


