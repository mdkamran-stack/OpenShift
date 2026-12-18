# Router

**1 It is software defined application LB (http/https)**  
**2 it basically runs as pod in the ocp nodes.**   
**3 It is simple haproxy software running as pod.**  
**4 By default in ocp router has deployed during the installation time through Operator.**   

***FLOW>> Client -- WorkerNodeIP:PortNumber-- ServiceIP --podIP***   
**Clinet --DNS--External LB --(Router1 Router2) -- Service**  

# FLOW 

***oc create deploy test --image=image name***     
***oc get pod***   
***oc expose deploy test --port=8080***   
***oc get service***  
***oc expose service service name***
***oc get route***   


