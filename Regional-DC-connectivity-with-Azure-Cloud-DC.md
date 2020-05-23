# The goal is to secure the connectivity between regional data centre on premise and on Azure Cloud.
## The cost effective under limited bandwidth, it can be proposed to use site to site VPN Gateway option.
Consider the situation that data is stored on Azure about a patient and doctor wants to see the patient history by accessing the front end application deployed into local data centre. The below layout will solve this problem.
The VPN Gateway has 3 mode of connectivity depending on endpoint connections
* On premise data centre to Azure - site to site connection IPSec IKS VPN
* Single Device to Azure - point to site connection 
* One Azure N/W to another Azure N/W - network to network connection

![Azure VPN Gateway](https://docs.microsoft.com/en-gb/learn/modules/connect-on-premises-network-with-vpn-gateway/media/2-vpngateway-site-to-site-connection-diagram.svg)

