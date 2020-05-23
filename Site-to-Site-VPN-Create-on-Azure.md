Now we are ready to complete your site-to-site VPN gateway by creating the public IP addresses, virtual network gateways, connections. Remember that you used placeholders for the public IP address references when you created your local network gateways. So one of your tasks now is to update these gateways with the actual public IP addresses assigned to your virtual network gateways.

Ideally, the public IP addresses and virtual network gateways should be created before the local network gateways. In this exercise, you'll see how to update the local network gateways.

# Create Azure-side VPN Gateway
$RG="cloud-rg"

$ az network public-ip create \
    --resource-group $RG \
    --name PIP-VNG-Azure-VNet-1 \
    --allocation-method Dynamic

$ az network vnet-gateway create \
    --resource-group $RG \
    --name VNG-Azure-VNet-1 \
    --public-ip-address PIP-VNG-Azure-VNet-1 \
    --vnet Azure-VNet-1 \
    --gateway-type Vpn \
    --vpn-type RouteBased \
    --sku VpnGw1 \
    --no-wait

# Create on-premise VPN Gateway
$HRG="home-rg"

$az network public-ip create \
    --resource-group [sandbox resource group name] \
    --name PIP-VNG-HQ-Network \
    --allocation-method Dynamic

$az network vnet-gateway create \
    --resource-group [sandbox resource group name] \
    --name VNG-HQ-Network \
    --public-ip-address PIP-VNG-HQ-Network \
    --vnet HQ-Network \
    --gateway-type Vpn \
    --vpn-type RouteBased \
    --sku VpnGw1 \
    --no-wait

# Monitor the resource creation
$watch -d -n 5 az network vnet-gateway list \
    --resource-group $RG \
    --output table

$watch -d -n 5 az network vnet-gateway list \
    --resource-group $HRG \
    --output table

# Update the local network IP address references
$az network vnet-gateway list \
    --resource-group $RG \
    --query "[?provisioningState=='Succeeded']" \
    --output table

$az network vnet-gateway list \
    --resource-group $HRG \
    --query "[?provisioningState=='Succeeded']" \
    --output table

$PIPVNGAZUREVNET1=$(az network public-ip show \
    --resource-group $RG \
    --name PIP-VNG-Azure-VNet-1 \
    --query "[ipAddress]" \
    --output tsv)

$az network local-gateway update \
    --resource-group $RG \
    --name LNG-Azure-VNet-1 \
    --gateway-ip-address $PIPVNGAZUREVNET1

$PIPVNGHQNETWORK=$(az network public-ip show \
    --resource-group $HRG \
    --name PIP-VNG-HQ-Network \
    --query "[ipAddress]" \
    --output tsv)

$az network local-gateway update \
    --resource-group $HRG \
    --name LNG-HQ-Network \
    --gateway-ip-address $PIPVNGHQNETWORK

# # Create the connections
Create the shared key to use for the connections. In the following command, replace <shared key> with a text string to use for the IPSec pre-shared key. The pre-shared key is a string of printable ASCII characters no longer than 128 characters. You'll use this pre-shared key on both connections.

$SHAREDKEY=mysecretkey9k
# Run the below command to create the connections
$az network vpn-connection create \
    --resource-group $RG \
    --name Azure-VNet-1-To-HQ-Network \
    --vnet-gateway1 VNG-Azure-VNet-1 \
    --shared-key $SHAREDKEY \
    --local-gateway2 LNG-HQ-Network

$az network vpn-connection create \
    --resource-group $HRG \
    --name HQ-Network-To-Azure-VNet-1  \
    --vnet-gateway1 VNG-HQ-Network \
    --shared-key $SHAREDKEY \
    --local-gateway2 LNG-Azure-VNet-1


# Verify that the connection is established
$az network vpn-connection show \
    --resource-group $RG \
    --name Azure-VNet-1-To-HQ-Network  \
    --output table \
    --query '{Name:name,ConnectionStatus:connectionStatus}'

$az network vpn-connection show \
    --resource-group $HRG \
    --name HQ-Network-To-Azure-VNet-1  \
    --output table \
    --query '{Name:name,ConnectionStatus:connectionStatus}'

# The subnets, and connections, with logical connection points, is shown in this diagram. Virtual machines deployed in the Services and Applications subnets can now communicate with each other, now that the VPN connections have been successfully established.

![Site to Site Connections](https://docs.microsoft.com/en-gb/learn/modules/connect-on-premises-network-with-vpn-gateway/media/4-resources-deployed-during-exercise-final.svg)