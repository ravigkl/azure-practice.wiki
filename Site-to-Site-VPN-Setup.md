# Let's assume we have the below N/W setup is on Azure and on premise
[https://docs.microsoft.com/en-gb/learn/modules/connect-on-premises-network-with-vpn-gateway/media/3-network-topology-used-in-exercise.svg](Azure and on-premise n/w)

For the sake of the exercise, we are considering to use Azure VPN for on-premise VPN which can be replaced by the actual VPN available on premise.
In the diagram, notice that the local network gateway names in each location reflect the target networks rather than the source network. This is a good practice. It clarifies that the local network gateway refers to the other network that you're connecting to.
***
`
### 1. Run the below code to create VNet named Azure-VNet-1 and Subnet named Services

$RG="cloud-rg"

$az network vnet create \
    --resource-group $RG \
    --name Azure-VNet-1 \
    --address-prefix 10.0.0.0/16 \
    --subnet-name Services \
    --subnet-prefix 10.0.0.0/24

### 2. Run the below command to create the GatewaySubnet subnet to Azure-VNet-1
$az network vnet subnet create \
    --resource-group $RG \
    --vnet-name Azure-VNet-1 \
    --address-prefix 10.0.255.0/27 \
    --name GatewaySubnet
### 3. Run the below command to create the LNG-HQ-Network local network gateway
$az network local-gateway create \
    --resource-group $RG \
    --gateway-ip-address **94.0.252.160** \
    --name LNG-HQ-Network \
    --local-address-prefixes 172.16.0.0/16
**This gateway represents the on-premises network that you're connecting to. The IP address specified as the remote gateway (which is the simulated on-premises network) will need to be updated later because it doesn't exist yet in our scenario.**

***
##Simulated on-premise Network and supporting resources setup
### 1. Run the following command to create HQ-Network virtual network and Application subnet.
$HRG="home-rg"
$az network vnet create \
    --resource-group $HRG \
    --name HQ-Network \
    --address-prefix 172.16.0.0/16 \
    --subnet-name Applications \
    --subnet-prefix 172.16.0.0/24
### 2. Run the below command to add GatwaySubnet to HQ-Network
$az network vnet subnet create \
    --resource-group $HRG \
    --address-prefix 172.16.255.0/27 \
    --name GatewaySubnet \
    --vnet-name HQ-Network
### 3. Run the below command to create the LNG-Azure-VNet-1 local network
$az network local-gateway create \
    --resource-group $HRG \
    --gateway-ip-address 94.0.252.160 \
    --name LNG-Azure-VNet-1 \
    --local-address-prefixes 10.0.0.0/16
** Note: This gateway describes the Azure network that you're connecting to. You'll update the IP address specified as the remote gateway later**

##Verif the topology
### 1. Run the following command to verify that virtual networks have been successfully created
$ az network vnet list --output table
## 2. Run the following command to verify that the local network gateways have been created successfully
$ az network local-gateway list \
    --resource-group $RG \
    --output table

$ az network local-gateway list \
    --resource-group $HRG \
    --output table
![Deployed Resources Diagram](https://docs.microsoft.com/en-gb/learn/modules/connect-on-premises-network-with-vpn-gateway/media/3-resources-deployed-during-exercise.svg)