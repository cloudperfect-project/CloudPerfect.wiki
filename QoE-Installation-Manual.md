This page is created to help the users install the QoE Tool.
1. The first step for installing the QoE is to download the folder that contains all the appropriate files from GitHub repository: https://github.com/cloudperfect-project/CloudPerfect/tree/master/QoE_UItfa
2. The next step toward installing the QoE is to configure the HTTPD server. We recommend using the portainer tool for docker which has already established images and also a full Apache HTTP server. In the image configuration, only 2 sections are important to be filed the first section is about the IP needed and the other one is to map the htdocs folder to the place in the hard drive that the folder downloaded in the first step is stored.

![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/QoE%20WIKI%20Images/QoE_Install.png?raw=true)  


If you wish to use a commandline configuration when installing the Apache HTTPD use this command:
_sudo docker run -dit --name tecmint-web -p (port to access QoE) -v /home/user/website/:(path to QoE) httpd:2.4_
i.e(sudo docker run -dit --name tecmint-web -p 8080:80 -v /home/user/website/:/usr/local/apache2/htdocs/ httpd:2.4)
### Custom Build 
if you use a custom build of docker and a custom DB one extra step is required in order to connect to the DB. Go to line 11 in the QoE/js/dbService.js and change the ipAdress variable to the one of your mashine

![](https://github.com/cloudperfect-project/CloudPerfect/blob/master/files/QoE%20WIKI%20Images/ip_adress.PNG?raw=true)
  