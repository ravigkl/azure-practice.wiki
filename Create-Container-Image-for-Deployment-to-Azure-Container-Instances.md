## Overview
Azure Container Instances (ACI) enables deployment of Docker containers onto Azure infrastructure without provisioning any virtual machines or adopting a higher-level service.

## Steps involved are:
1. Clone application source code from GitHub
2. Create Container image from application source
3. Test the image in local Docker environment

## Pre-requisites
1. Azure-CLI Installed
2. Docker Installed

## Sample Application URL
[Sample Application GitHub](az container delete --resource-group myResourceGroup --name mycontainer)

## Build the container Image
**Dockerfile**
> FROM node:8.9.3-alpine
> RUN mkdir -p /usr/src/app
> COPY ./app/ /usr/src/app/
> WORKDIR /usr/src/app
> RUN npm install
> CMD node /usr/src/app/index.js

##Use the docker build command to create the container image and tag it as aci-tutorial-app:
$docker build ./aci-helloworld -t aci-tutorial-app

$docker images

## Run it locally for testing
$docker run -d -p 8080:80 aci-tutorial-app

## Create Azure Container Registry
$az group create --name myResourceGroup --location eastus

**Note: The container registry name must be unique within Azure, and contain 5-50 alphanumeric characters. Replace <acrName> with a unique name for your registry:**

$az acr create --resource-group myResourceGroup --name <acrName> --sku Basic

example: az acr create --resource-group myResourceGroup --name rsContainerRegistry001 --sku Basic

## Login to container registry
$az acr login --name rsContainerRegistry001

**Note: This command requires running the docker daemon, which is not supported in Azure Cloud Shell. You may want to use 'az acr login -n rsContainerRegistry001 --expose-token' to get an access token, which does not require Docker to be installed.**

You can perform manual login using the provided access token below, for example: 'docker login loginServer -u 00000000-0000-0000-0000-000000000000 -p accessToken'

## Tag container image
$az acr show --name <acrName> --query loginServer --output table
$az acr show --name rsContainerRegistry001 --query loginServer --output table

Now display the images
$docker images

**Tag the aci-tutorial-app image with the login server of your container registry. Also, add the :v1 tag to the end of the image name to indicate the image version number. Replace <acrLoginServer> with the result of the az acr show command you executed earlier.**
$docker tag aci-tutorial-app <acrLoginServer>/aci-tutorial-app:v1

## Push image to Azure Container Registry
Now that you've tagged the aci-tutorial-app image with the full login server name of your private registry, you can push the image to the registry with the docker push command. Replace <acrLoginServer> with the full login server name you obtained in the earlier step.
$docker push <acrLoginServer>/aci-tutorial-app:v1

$ docker push rsContainerRegistry001.azurecr.io/aci-tutorial-app:v1

> The push refers to a repository [rsContainerRegistry001.azurecr.io/aci-tutorial-app]
> 3db9cac20d49: Pushed
> 13f653351004: Pushed
> 4cd158165f4d: Pushed
> d8fbd47558a8: Pushed
> 44ab46125c35: Pushed
> 5bef08742407: Pushed
> v1: digest: sha256:ed67fff971da47175856505585dcd92d1270c3b37543e8afd46014d328f05715 size: 1576

## List the images
$az acr repository list --name rsContainerRegistry001 --output table

Example
$az acr repository list --name rsContainerRegistry001 --output table

## See the tag of specified image
$az acr repository show-tags --name <acrName> --repository aci-tutorial-app --output table


$az acr repository show-tags --name rsContainerRegistry001 --repository aci-tutorial-app --output table

## Deploy the container using the Azure CLI
### Get registry credentials
$az acr show --name <acrName> --query loginServer

**Note: A best practice for many scenarios is to create and configure an Azure Active Directory service principal with pull permissions to your registry. See Authenticate with Azure Container Registry from Azure Container Instances for sample scripts to create a service principal with the necessary permissions. Take note of the service principal ID and service principal password. You use these credentials to access the registry when you deploy the container.**

## Deploy to container
$az container create --resource-group myResourceGroup --name aci-tutorial-app --image <acrLoginServer>/aci-tutorial-app:v1 --cpu 1 --memory 1 --registry-login-server <acrLoginServer> --registry-username <service-principal-ID> --registry-password <service-principal-password> --dns-name-label <aciDnsLabel> --ports 80

## Verify deployment progress
$az container show --resource-group myResourceGroup --name aci-tutorial-app --query instanceView.state

## View Application name
$az container show --resource-group myResourceGroup --name aci-tutorial-app --query ipAddress.fqdn

## Log output
$az container logs --resource-group myResourceGroup --name aci-tutorial-app

## Clean up
$az group delete --name myResourceGroup
