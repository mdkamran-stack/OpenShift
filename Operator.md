# Operator
***Operators are basically the programs that are written for k8s basically they try to maintain the desired state with the actual state with the help of custom resources, Operators are client of K8s API server that
Basically runs the controller & try to maintain the state of k8s cluster eg: deployment & replica set controller they are try to maintain desired state***

# Operator It is an image runs as pod in the cluster then maintenance software via operator we can perform installation maintenance & updates. 

**two types of Operator**  
**Cluster Operator (openshift core operator)**  
**add-on operator** 
***Eg: Openshift-authentication  >> Service Whereas Opesnhift-authentication-operator >> Oatuh-operator***    
***if we delte operator our cvo cluster version operator will reinstall it***   

# Cvo maintain operator life cycle even upgrades 

## Add-on Operator
**olm operator reside on opesnhift-marketplce will scan source and gives to olm operator**

