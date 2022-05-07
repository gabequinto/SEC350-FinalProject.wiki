Welcome to the SEC350-FinalProject wiki!

| Tanner       | Gabe           | 
| ------------- |:-------------:|
| Firewall, Segmentation      | DNS, AD Server | 
| Linux Logs      |Windows Logs      |
| Documentation | Setting up SIEM      |

# Network Diagram
![image](https://user-images.githubusercontent.com/70591825/167274321-e5f6e42f-dcba-4738-98b0-0effa31e702d.png)



# SIEM Set-up
Our SIEM of choice was Loggly which is a cloud-based solution so no configuration was necessary. We selected to just sign up for a free trial as we did not want to pay for this service. To do this go to the Loggly home page [here](https://www.loggly.com/) and select 'Start Free Trial'. After this, you will be met with the screen below. 

![image](https://user-images.githubusercontent.com/78443183/167272109-9322a853-9cf5-44cc-9e0e-c189b912a4a6.png)

Fill out this information and you are all set. The subdomain name you set will be how you connect to the loggly dashboard through the browser.  

One thing that will be very important with Loggly is the customer token. To find this, after you are logged in, go the taskbar on the left side of the screen to 'Logs > Source Setup'. Once there, there is a taskbar on the top of the screen that has an option for 'Customer Tokens'. Select that and click  
 'Add New' to create a new customer token. 

![image](https://user-images.githubusercontent.com/78443183/167275191-711059c2-1b20-4062-9906-64023ff36659.png)


# Forwarding Logs on Linux
To forward the logs on the Linux systems we used Rsyslog.
https://documentation.solarwinds.com/en/success_center/loggly/content/admin/rsyslog-manual-configuration.htm
### Installing Rsyslog
_Ubuntu_ `sudo apt install rsyslog`  
_Centos_ `yum install rsyslog`
### Creating loggly.conf
*You will need to to got the /etc/rsyslog.d/ directory and make a file called loggly.conf*  
`template(name="LogglyFormat" type="string"
 string="<%pri%>%protocol-version% %timestamp:::date-rfc3339% %HOSTNAME% %app-name% %procid% %msgid% [_TOKEN_@41058 tag=\"TAG\"] %msg%\n")`  
In the line above you are creating a template that can be sent over to loggly. This tempete also includes a space for the customer token. This token is used to communicate with your specific loggly server! There is also a tag so that you can specifically look up this machine or tag on the dashboard!

`Send messages to Loggly over TCP using the template.
action(type="omfwd" protocol="tcp" target="logs-01.loggly.com" port="514" template="LogglyFormat")`  
This line uses the TCP protocol to send logs to logs-01.loggly.com which is an important part because this connection will allow you to see the logs on your specific customer dashboard.  

Port 514 is being used here because we are not using TLS in our example. If you would like to use TLS then you can use port 6514.  

These two lines will be used on all of your Linux systems. With this, they will take all of the logs in the /var/log/ directory and forward them to the Logging server. 

## Testing loggly
`curl -O https://www.loggly.com/install/configure-linux.sh`  
`sudo bash configure-linux.sh -a group13 -t TOKEN -u USERNAME --insecure`  
This will run a script that will check your config file. It checks to see if your conf file is named 22-loggly.conf so if it is not, it will make one for you!  
# NXLog on Windows
The first step is to install Nxlog. If you have it installed skip this step, if not, use the link [here](https://nxlog.co/products/nxlog-community-edition/download) and choose the latest windows package. Next, navigate to the nxlog.conf file located at `C:\Program Files\nxlog\conf\nxlog.conf` and replace the contents of that file with the content found [here](https://github.com/gabequinto/SEC350-FinalProject/blob/main/nxlog.conf). Next, restart Nxlog using the services tool. To view the logs, enter 'tag:windows' into the loggly log search. 

## Explanation of How the logs are transported
The logs are being transported using TCP on port 514

# Firewall Config
A few notes about the firewall config. You will have to whitelist the logs01-loggly.conf [IPs](https://support.solarwinds.com/SuccessCenter/s/article/List-of-Static-IP-addresses-for-hostname-logs01-loggly-com?language=en_US)  
[[ Firewall Config ]]

# VPN 

#### Firewall Config
------
For our firewall we chose to use Vyos. Please see [here](https://github.com/gabequinto/SEC350-FinalProject/wiki/Firewall-Config) for the configuration and rules need to allow the VPN to function. After adding the VPN rules it is time to configure the interface. To do this run the following commands (Note the traveler keys are generated in the Traveler-tg Config section below):

     set interfaces wireguard wg0 address '10.0.99.1/24'
     set interfaces wireguard wg0 peer traveler-yourname allowed-ips '10.0.99.100/32'
     set interfaces wireguard wg0 peer traveler-yourname public-key traveler-key-goes-here
     set interfaces wireguard wg0 port '51820'
     run generate pki wireguard key-pair install interface wg0 

#### Traveler-tg Config
-------
For a VPN we selected to use Wireguard on our traveler-tg system which is running Ubuntu. To install Wireguard use the command `sudo apt install wireguard`. 

Use the command `wg genkey | sudo tee /etc/wireguard/private.key` to generate a private key for Wireguard.   
Next use the command `sudo cat /etc/wireguard/private.key | wg pubkey | sudo tee /etc/wireguard/public.key` to generate the corresponding public key. 


Following this, create a file named 'wg0.conf' and insert the following content:

      [Interface]
      PrivateKey = <TRAVELER PRIVATE KEY>
      Address = 10.0.99.100/32
      [Peer]
      PublicKey = <PEER PUBLIC KEY>
      EndPoint = 10.0.17.113:51820
      AllowedIPs = 10.0.99.1/32, 172.16.200.0/28

Next run the command `sudo wg-quick up wg0` to bring the interface up. If there is a need to bring the interface down use the command `sudo wg-quick down wg0`. 


