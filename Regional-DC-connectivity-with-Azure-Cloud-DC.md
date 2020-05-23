# The goal is to secure the connectivity between regional data centre on premise and on Azure Cloud.
## The cost effective under limited bandwidth, it can be proposed to use site to site VPN Gateway option.
Consider the situation that data is stored on Azure about a patient and doctor wants to see the patient history by accessing the front end application deployed into local data centre. The below layout will solve this problem.
The VPN Gateway has 3 mode of connectivity depending on endpoint connections
* On premise data centre to Azure - site to site connection IPSec IKS VPN
* Single Device to Azure - point to site connection 
* One Azure N/W to another Azure N/W - network to network connection


![Azure VPN Gateway](https://docs.microsoft.com/en-gb/learn/modules/connect-on-premises-network-with-vpn-gateway/media/2-vpngateway-site-to-site-connection-diagram.svg)


***
While creating VPN gateway, we have to specify the type, which is either policy based or role based. The preferred choice is route based VPN.
`VPN gateway sizes
The capabilities of your VPN gateway are determined by the SKU or size that you deploy. This table shows the main capabilities of each available SKU:

SKU	Site-to-site/VNet-to-VNet tunnels	Aggregate throughput benchmark	Border Gateway Protocol (BGP) support
Basic*	Maximum: 10	100 Mbps	Not supported
VpnGw1/Az	Maximum: 30	650 Mbps	Supported
VpnGw2/Az	Maximum: 30	1 Gbps	Supported
VpnGw3/Az	Maximum: 30	1.25 Gbps	Supported
Basic VPN Gateway should only be used for Dev/Test workloads. In addition, it is unsupported to migrate from Basic to the VpnGW1/2/3/Az skus at a later time without having to remove the gateway and redeploy.`