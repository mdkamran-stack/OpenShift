## we used velero for backup the clusters

Velero is an open-source tool used to back up, restore, and migrate Kubernetes cluster resources and persistent volumes.

What does Velero do?
Backup: Takes backups of Kubernetes resources such as Deployments, Services, ConfigMaps, Secrets, and Persistent Volume Claims.

Restore: Restores Kubernetes resources after accidental deletion or cluster failure.

Migration: Helps migrate applications and resources between Kubernetes clusters.

Disaster Recovery: Helps recover applications when a cluster fails.

Scheduled Backups: Supports automated backups at regular intervals.

## How do you secure openshift cluster   

**1 RABC authentication & autherization**  
**2 Network policy NetworkPolicy controls communication between pods and namespaces.**  
**3 secure a pod using SCC**  
**4 Container image security, Never deploy untrusted or vulnerable container images.**  
**5 Secrets management Hashicorp vault**   

