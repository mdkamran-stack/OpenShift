# vm miration to openshift



## cold migration it is default migration type. The source VM is shutdown and then the data is transfered to the target openshift cluster after the transfer is complete the vm is powered on in openshift virtualization.

## Warm miration : Warm migration handles the migration in two stages:
***The precopy stage uses snapshort on the source VM provider to copy VM data while the VM is running. on its copyying is donw then will perform cutover. will plan and schedule cutover. 
