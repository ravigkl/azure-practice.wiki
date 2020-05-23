# Let's assume we have the below N/W setup is on Azure and on premise
[https://docs.microsoft.com/en-gb/learn/modules/connect-on-premises-network-with-vpn-gateway/media/3-network-topology-used-in-exercise.svg](Azure and on-premise n/w)

For the sake of the exercise, we are considering to use Azure VPN for on-premise VPN which can be replaced by the actual VPN available on premise.
In the diagram, notice that the local network gateway names in each location reflect the target networks rather than the source network. This is a good practice. It clarifies that the local network gateway refers to the other network that you're connecting to.
***
`
### Run the below code to create VNet named Azure-VNet-1 and Subnet named Services
`
$RG="cloud-rg"

$az network vnet create \
    --resource-group $RG \
    --name Azure-VNet-1 \
    --address-prefix 10.0.0.0/16 \
    --subnet-name Services \
    --subnet-prefix 10.0.0.0/24
`
