# Create the Container based Application
## 1. Create group
$az group create --name myResourceGroup --location eastus
## 2. Create Container app based on the available image
$az container create --resource-group  myResourceGroup --name mycontainer --image mcr.microsoft.com/azuredocs/aci-helloworld --dns-name-label aci-rs-demo --ports 80
## 3. Show the FQDN of the application
$az container show --resource-group myResourceGroup --name mycontainer --query "{FQDN:ipAddress.fqdn, ProvisioningState:provisioningState}" --out table
##  4. Show the application log
$az container logs --resource-group myResourceGroup --name mycontainer
## 5. Attach application log for monitoring
$az container attach --resource-group myResourceGroup --name mycontainer
## 6. Delete and clean the resource and container
$az container delete --resource-group myResourceGroup --name mycontainer