The Cisco CBS 250 does not have dhcp snooping so an alternative method is to prevent the rogue dhcp server to respond to DHCP requests
create this ACL then add it to all the interfaces. Do not add it to the proper DHCP server's interface or it will get blocked.

Got the idea from [https://community.hpe.com/t5/switches-hubs-and-modems/stopping-cients-acting-as-rogue-dhcp-servers-on-vlan-s/td-p/3806896](https://community.hpe.com/t5/switches-hubs-and-modems/stopping-cients-acting-as-rogue-dhcp-servers-on-vlan-s/td-p/3806896)
***

    ip access-list extended roguedhcp
    deny udp 0.0.0.0 255.255.255.255 bootps 0.0.0.0 255.255.255.255 bootpc ace-priority 20 log-input
    permit ip any any ace-priority 40
    exit
    
    int range g2-48
    service-acl input roguedhcp default-action permit-any
    exit
***

`14-Mar-2024 04:28:39 :%3SWCOS-I-LOGACLINETPORTS: gi7: deny ACE IPv4(UDP) 192.168.150.254(67) -> 255.255.255.255(68),trapped`

