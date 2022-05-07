Welcome to the SEC350-FinalProject wiki!

| Tanner       | Gabe           | 
| ------------- |:-------------:|
| Firewall, Segmentation      | DNS, AD Server | 
| Linux Logs      |Windows Logs      |
| Documentation | Setting up SIEM      |

# Network Diagram
![image](https://user-images.githubusercontent.com/70591825/167272212-80fe9ee4-f0dd-4fd0-9da8-fbe9485809de.png)

# SIEM Set-up
Our SIEM of choice was Loggly which is a cloud-based solution so no configuration was necessary. We selected to just sign up for a free trial as we did not want to pay for this service. To do this go the Loggly home page [here](https://www.loggly.com/) and select 'Start Free Trial'. After this you will be met with the screen below. 

![image](https://user-images.githubusercontent.com/78443183/167272109-9322a853-9cf5-44cc-9e0e-c189b912a4a6.png)

Fill out this information and you are all set. 
# Forwarding Logs on Linux

# NXLog on Windows
### Windows Logs to Loggly
-------
The first step is to install Nxlog. If you have it installed skip this step, if not, use the link [here](https://nxlog.co/products/nxlog-community-edition/download) and choose the latest windows package. Next navigate to the nxlog.conf file located at `C:\Program Files\nxlog\conf\nxlog.conf` and replace the contents of that file with the content found [here](https://github.com/gabequinto/SEC350-FinalProject/blob/main/nxlog.conf). Next, restart Nxlog using the services tool. To view the logs, enter 'tag:windows' into the loggly log search. 

## Explanation on How the logs are transported