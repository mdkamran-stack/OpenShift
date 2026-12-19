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

# Role Access session: RBAC determines whether user can perform certian action within the cluster or project

## Rule > Allowed actions for object or groups of object.

## ROle > Set of rules: users & groups can be associated with multiple roles.

## Rolebinding >> Assignment of users or groups of a role.  

***Cluster RBAC Roles & binding that apply across all projects.***
***Local RBAC Roles & binding that are scoped to a given projcet .local role binding can referenced both cluster & local roles.***


