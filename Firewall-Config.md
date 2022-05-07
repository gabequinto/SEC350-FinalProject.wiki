# Firewall Config

***

# Zone-policy
set zone-policy zone DMZ from LAN firewall name 'LAN-to-DMZ'  
set zone-policy zone DMZ from MGMT firewall name 'MGMT-to-DMZ'  
set zone-policy zone DMZ from WAN firewall name 'WAN-to-DMZ'  
set zone-policy zone DMZ interface 'eth1'  
set zone-policy zone LAN from DMZ firewall name 'DMZ-to-LAN'  
set zone-policy zone LAN from MGMT firewall name 'MGMT-to-LAN'  
set zone-policy zone LAN from WAN firewall name 'WAN-to-LAN'  
set zone-policy zone LAN interface 'eth2'  
set zone-policy zone MGMT from DMZ firewall name 'DMZ-to-MGMT'  
set zone-policy zone MGMT from LAN firewall name 'LAN-to-MGMT'  
set zone-policy zone MGMT from VPN firewall name 'VPN-to-MGMT'  
set zone-policy zone MGMT from WAN firewall name 'WAN-to-MGMT'  
set zone-policy zone MGMT interface 'eth3'  
set zone-policy zone VPN from MGMT firewall name 'MGMT-to-VPN'  
set zone-policy zone VPN interface 'wg0'  
set zone-policy zone WAN from DMZ firewall name 'DMZ-to-WAN'  
set zone-policy zone WAN from LAN firewall name 'LAN-to-WAN'  
set zone-policy zone WAN from MGMT firewall name 'MGMT-to-WAN'  
set zone-policy zone WAN interface 'eth0'  
# DNS
set service dns forwarding allow-from '172.16.50.0/29'  
set service dns forwarding allow-from '172.16.150.0/24'  
set service dns forwarding listen-address '172.16.50.2'  
set service dns forwarding listen-address '172.16.150.2'  
set service dns forwarding system  
set service ssh listen-address '0.0.0.0'  
set service ssh listen-address '172.16.150.2'  
set service ssh loglevel 'verbose'  

# System
set system config-management commit-revisions '100'    
set system console    
set system host-name 'fw1-tg'    
set system login user tgadmin authentication encrypted-password  
set system login user vyos authentication encrypted-password   
set system name-server '10.0.17.2'  
set system ntp server time1.vyos.net  
set system ntp server time2.vyos.net  
set system ntp server time3.vyos.net  
set system syslog global facility all level 'info'  
set system syslog global facility protocols level 'debug'  
set system syslog host 172.16.200.10 facility kern level 'debug'  
set system syslog host 172.16.200.10 format octet-counted  
set system syslog host 172.16.200.10 port '514'  
set system syslog host logs-01.loggly.com facility kern level 'debug'  
set system syslog host logs-01.loggly.com format octet-counted  
set system syslog host logs-01.loggly.com port '514'  

# NAT 
set nat source rule 10 description 'NAT From DMZ to WAN'  
set nat source rule 10 outbound-interface 'eth0'  
set nat source rule 10 source address '172.16.50.0/29'  
set nat source rule 10 translation address 'masquerade'   
set nat source rule 20 description 'NAT FROM LAN TO WAN'  
set nat source rule 20 outbound-interface 'eth0'  
set nat source rule 20 source address '172.16.150.0/24'  
set nat source rule 20 translation address 'masquerade'  
set nat source rule 30 description 'NAT FROM MGMT TO WAN'  
set nat source rule 30 outbound-interface 'eth0'  
set nat source rule 30 source address '172.16.200.0/28'    
set nat source rule 30 translation address 'masquerade'  
set protocols static route 0.0.0.0/0 next-hop 10.0.17.2  
set protocols static route 172.16.200.0/28 next-hop 172.16.150.2  

# Interfaces 
set interfaces ethernet eth0 address '10.0.17.113/24'  
set interfaces ethernet eth0 description 'FINAL-WAN'  
set interfaces ethernet eth1 address '172.16.50.2/29'  
set interfaces ethernet eth1 description 'FINAL_DMZ'  
set interfaces ethernet eth2 address '172.16.150.2/24'  
set interfaces ethernet eth2 description 'FINAL_LAN'  
set interfaces ethernet eth3 address '172.16.200.2/28'  
set interfaces ethernet eth3 description 'FINAL-MGMT'  
set interfaces wireguard wg0 address '10.0.99.1/24'  
set interfaces wireguard wg0 peer traveler-tgadmin allowed-ips '10.0.99.100/32'  
set interfaces wireguard wg0 peer traveler-tgadmin public-key ''  
set interfaces wireguard wg0 port '51820'  
set interfaces wireguard wg0 private-key ''  

# Firewall Rules
## Group Address to allow access to logs-01.loggy.com
set firewall group address-group loggly-v4 address '52.207.148.108'  
set firewall group address-group loggly-v4 address '75.101.233.97'  
set firewall group address-group loggly-v4 address '54.236.80.3'  
set firewall group address-group loggly-v4 address '54.236.79.251'  
set firewall group address-group loggly-v4 address '54.236.68.122'  
set firewall group address-group loggly-v4 address '54.236.129.133'  
set firewall group address-group loggly-v4 address '54.209.84.18'  
set firewall group address-group loggly-v4 address '54.175.252.46'  
set firewall group address-group loggly-v4 address '54.164.8.26'  
set firewall group address-group loggly-v4 address '54.152.104.18'  
set firewall group address-group loggly-v4 address '52.90.52.15'  
set firewall group address-group loggly-v4 address '52.73.201.133'  
set firewall group address-group loggly-v4 address '52.21.83.61'  
set firewall group address-group loggly-v4 address '52.34.108.226'  
set firewall group address-group loggly-v4 address '52.33.155.26'  
set firewall group address-group loggly-v4 address '52.27.132.196'  
set firewall group address-group loggly-v4 address '52.24.177.168'    
set firewall group address-group loggly-v4 address '52.24.1.210'  
set firewall group address-group loggly-v4 address '52.10.127.183'   
set firewall group address-group loggly-v4 address '52.73.201.115'  
set firewall group address-group loggly-v4 address '52.4.248.180'  

## DMZ-to-LAN
> set firewall name DMZ-to-LAN default-action 'drop'  
> set firewall name DMZ-to-LAN enable-default-log  
> set firewall name DMZ-to-LAN rule 1 action 'accept'  
> set firewall name DMZ-to-LAN rule 1 state established 'enable'  
> set firewall name DMZ-to-LAN rule 10 action 'accept'  
> set firewall name DMZ-to-LAN rule 10 destination port '514'  
> set firewall name DMZ-to-LAN rule 10 protocol 'udp'  
> set firewall name DMZ-to-MGMT default-action 'drop'  
> set firewall name DMZ-to-MGMT enable-default-log  
> set firewall name DMZ-to-MGMT rule 1 action 'accept'  
> set firewall name DMZ-to-MGMT rule 1 state established 'enable'  
## DMZ-to-WAN
> set firewall name DMZ-to-WAN default-action 'drop'  
> set firewall name DMZ-to-WAN enable-default-log  
> set firewall name DMZ-to-WAN rule 1 action 'accept'  
> set firewall name DMZ-to-WAN rule 1 state established 'enable'  
> set firewall name DMZ-to-WAN rule 10 action 'accept'  
> set firewall name DMZ-to-WAN rule 10 destination group address-group 'loggly-v4'  
> set firewall name DMZ-to-WAN rule 10 destination port '514'  
> set firewall name DMZ-to-WAN rule 10 protocol 'tcp'  
> set firewall name DMZ-to-WAN rule 10 source address '172.16.50.5'  
## LAN-to-MGMT
> set firewall name LAN-TO-MGMT rule 40 action 'accept'  
> set firewall name LAN-TO-MGMT rule 40 destination address '172.16.200.11'  
> set firewall name LAN-TO-MGMT rule 40 destination port '3389'  
> set firewall name LAN-TO-MGMT rule 40 protocol 'tcp'  
> set firewall name LAN-TO-MGMT rule 40 source address '10.0.99.100'  
## LAN-to-DMZ
> set firewall name LAN-to-DMZ default-action 'drop'  
> set firewall name LAN-to-DMZ enable-default-log  
> set firewall name LAN-to-DMZ rule 10 action 'accept'  
> set firewall name LAN-to-DMZ rule 10 destination address '172.16.50.0/29'  
> set firewall name LAN-to-DMZ rule 10 destination port '22'  
> set firewall name LAN-to-DMZ rule 10 protocol 'tcp'    
> set firewall name LAN-to-DMZ rule 10 source address '172.16.200.11'  
> set firewall name LAN-to-DMZ rule 20 action 'accept'  
> set firewall name LAN-to-DMZ rule 20 destination address '172.16.50.5'  
> set firewall name LAN-to-DMZ rule 20 destination port '80'  
> set firewall name LAN-to-DMZ rule 20 protocol 'tcp'  
## LAN-to-MGMT
> set firewall name LAN-to-MGMT default-action 'drop'  
> set firewall name LAN-to-MGMT enable-default-log  
> set firewall name LAN-to-MGMT rule 1 action 'accept'  
> set firewall name LAN-to-MGMT rule 1 state established 'enable'  
> set firewall name LAN-to-MGMT rule 10 action 'accept'  
> set firewall name LAN-to-MGMT rule 10 destination port '514'  
> set firewall name LAN-to-MGMT rule 10 protocol 'udp'  

## LAN-to-WAN
> set firewall name LAN-to-WAN default-action 'drop'  
> set firewall name LAN-to-WAN enable-default-log  
> set firewall name LAN-to-WAN rule 1 action 'accept'  
## MGMT-to-DMZ
> set firewall name MGMT-to-DMZ default-action 'drop'  
> set firewall name MGMT-to-DMZ enable-default-log  
> set firewall name MGMT-to-DMZ rule 10 action 'accept'  
> set firewall name MGMT-to-DMZ rule 10 destination address '172.16.50.0/29'  
> set firewall name MGMT-to-DMZ rule 10 destination port '22'  
> set firewall name MGMT-to-DMZ rule 10 protocol 'tcp'  
> set firewall name MGMT-to-DMZ rule 10 source address '172.16.200.11'  
> set firewall name MGMT-to-DMZ rule 20 action 'accept'  
> set firewall name MGMT-to-DMZ rule 20 destination address '172.16.50.0/29'  
> set firewall name MGMT-to-DMZ rule 20 destination port '80'  
> set firewall name MGMT-to-DMZ rule 20 protocol 'tcp'  
> set firewall name MGMT-to-DMZ rule 20 source address '172.16.200.11'  
## MGMT-to-LAN
> set firewall name MGMT-to-LAN default-action 'drop'  
> set firewall name MGMT-to-LAN enable-default-log  
> set firewall name MGMT-to-LAN rule 1 action 'accept'  
> set firewall name MGMT-to-LAN rule 10 action 'accept'  
> set firewall name MGMT-to-LAN rule 10 destination port '22'    
> set firewall name MGMT-to-LAN rule 10 protocol 'tcp'    
> set firewall name MGMT-to-LAN rule 10 source address '172.16.200.11'    
## MGMT-to-VPN
> set firewall name MGMT-to-VPN default-action 'drop'    
> set firewall name MGMT-to-VPN enable-default-log    
> set firewall name MGMT-to-VPN rule 1 action 'accept'
## MGMT-to-WAN  
> set firewall name MGMT-to-WAN default-action 'drop'   
> set firewall name MGMT-to-WAN enable-default-log  
> set firewall name MGMT-to-WAN rule 1 action 'accept'  
> set firewall name MGMT-to-WAN rule 10 action 'accept'  
> set firewall name MGMT-to-WAN rule 10 destination group address-group 'loggly-v4'  
> set firewall name MGMT-to-WAN rule 10 destination port '514'  
> set firewall name MGMT-to-WAN rule 10 protocol 'tcp'  
> set firewall name MGMT-to-WAN rule 10 source address '172.16.200.10'  

## VPN-to-MGMT
> set firewall name VPN-to-MGMT default-action 'drop'  
> set firewall name VPN-to-MGMT enable-default-log  
> set firewall name VPN-to-MGMT rule 1 action 'accept'  
> set firewall name VPN-to-MGMT rule 1 destination address '172.16.200.11'  
> set firewall name VPN-to-MGMT rule 1 destination port '22'  
> set firewall name VPN-to-MGMT rule 1 protocol 'tcp'  
> set firewall name VPN-to-MGMT rule 1 source address '10.0.99.100'  

## WAN-to-DMZ  
> set firewall name WAN-to-DMZ default-action 'drop'  
> set firewall name WAN-to-DMZ enable-default-log  
> set firewall name WAN-to-DMZ rule 1 action 'accept'  
> set firewall name WAN-to-DMZ rule 1 state established 'enable'  
> set firewall name WAN-to-DMZ rule 10 action 'accept'  
> set firewall name WAN-to-DMZ rule 10 description 'Allow WAN Access to Web01 HTTP'  
> set firewall name WAN-to-DMZ rule 10 destination address '172.16.50.5'  
> set firewall name WAN-to-DMZ rule 10 destination port '80'  
> set firewall name WAN-to-DMZ rule 10 protocol 'tcp'  
> set firewall name WAN-to-DMZ rule 20 action 'accept'  
> set firewall name WAN-to-DMZ rule 20 destination address '172.16.50.5'  
> set firewall name WAN-to-DMZ rule 20 destination port '22'  
> set firewall name WAN-to-DMZ rule 20 protocol 'tcp'  
> set firewall name WAN-to-DMZ rule 20 source address '10.0.17.44'    

## WAN-to-LAN
> set firewall name WAN-to-LAN default-action 'drop'  
> set firewall name WAN-to-LAN enable-default-log  
> set firewall name WAN-to-LAN rule 1 action 'accept'  
> set firewall name WAN-to-LAN rule 1 state established 'enable'    

## WAN-to-MGMT
> set firewall name WAN-to-MGMT default-action 'drop'  
> set firewall name WAN-to-MGMT enable-default-log  
> set firewall name WAN-to-MGMT rule 1 action 'accept'  




