1 > By default login 
1Virtual User: Kubeadmin & password
2 Certificate based

#Kubeconfig file conation super user certificates. 

***CP kubeconfig  .kube/config  << It is certificate based login***
***oc login -u kubeadmin -p token httpss://api.example.com << known as Passwd based login***

**OC get users**
**oc get identities**
**oc delete user username**
**oc delete identities.user.openshift.io  Identities of user**


# Step-by-Step Note: Add a New htpasswd User in OpenShift

## step1 Switch to Superuser Session
## Export Current htpasswd Entries from the Secret
## Add the New User with htpasswd
## Update the OpenShift Secret
## Reload OAuth Pods (If Needed)

# Custom Role Session2 

