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

## What is required to required to deploy VPN gateway, the below diagram shows it
![Required Resources for VPN Gateway](https://docs.microsoft.com/en-gb/learn/modules/connect-on-premises-network-with-vpn-gateway/media/2-resource-requirements-for-vpn-gateway.svg)

##HA Scenario - Active/Standby. It is default setting. I is restored in few seconds for planned and in 90 seconds in case of unplanned distruptions.
![HA - Active/Standby](https://docs.microsoft.com/en-gb/learn/modules/connect-on-premises-network-with-vpn-gateway/media/2-active-standby.svg)

##HA - Active/Active using BGP routing protocol
![HA - Active/Active](https://docs.microsoft.com/en-gb/learn/modules/connect-on-premises-network-with-vpn-gateway/media/2-dual-redundancy.svg)