# Wordpress Window Server



## Description
Using research from prior labs, YouTube, and so on I installed and configured a **Windows IIS Web Server** on VM Workstation on **Windows Server**.  In addition I used HTTPS to host WordPress.  

## Overview
* Used Windows Server, Server Manager to install and configure Windows IIS






# Using VMware Workstation
* Login with the Administrator Credentials for now

Password: **Ch@mpl@1n!22**

* Navigate to the **Windows Server 2025** workstation
* Go to Local Server --> Select Computer Name --> Rename --> ad01-daniel --> Restart VM
* Go to the Dashboard --> Manage --> Add Roles and Features
* Click Next --> Select Role-based or feature-based installation --> Next Until **Server Roles**
* Select **Web Server IIS** --> Add Features
* Next Until Confirmation --> Select Restart Automatically if required --> Install

Should look like: ![image](https://github.com/user-attachments/assets/1dd16015-c51f-4afc-bf52-6c1abcb560f9)

Now Close Server Manager

## Navigate to **Windows Tools** --> **Internet Information Services (IIS) Manager**
![image](https://github.com/user-attachments/assets/bee7cb79-722a-404d-bca9-76a36dbcc1cb)

Since I renamed it to ad01-daniel (because that's what I'm used too), I expand **AD01-DANIEL** and then I expand **Sites**

* Select Default Web Site
* Run **iexplore** (by typing into Windows Search), Microsoft Edge (I used this one), or Google Chrome and search up **localhost** or type the IP address of the machine
In this case it is: **192.168.75.136**



* Navigate to **File Explore** --> Local Disk (C:) --> **inetpub** --> **wwwroot**: 
![image](https://github.com/user-attachments/assets/b1fbe08b-6bdc-4b84-aebc-f6b5ae28acdb)
***


* Inside Right Click and Create a new Text Document --> Open it 
* Inside the Notepad doc type something like: 
![image](https://github.com/user-attachments/assets/ea6f2932-d4ef-4db0-ab65-283918cc60dc)
***
Save as with the filename: **index.html**

* Navigate back to Default Web Site --> Double Click Default Document --> Locate our **index.html** (not index.htm)
* Select Move up on the right side until inxed.html is at the top:
![image](https://github.com/user-attachments/assets/1ef8d84b-3f75-4026-9170-74070ed3952e)
***
* Close Internet Information Services (IIS) Manager
* In wwwroot a **web.config** CONFIG File should be there now:
![image](https://github.com/user-attachments/assets/694b0639-8be2-41bf-b9be-53a6116d121f)
***
## Now I can access my own html document through localhost

