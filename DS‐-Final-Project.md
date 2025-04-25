# Wordpress Window Server



## Description
* I installed and configured IIS using VMware Workstation on a **Windows Server**
* Made a Wordpress Website
* In addition I used HTTPS to host WordPress.  

## Overview
* Used Windows Server, Server Manager to install and configure Windows IIS
* Using research from prior labs, YouTube, and other sources to learn what is necessary for Web Server
* Download the necessary resources for everything to work **(php, MySQL, C++ redist, wordpress, etc)**
* Configure a working Wordpress Website
* Get the website to load using HTTPS






# Using VMware Workstation
* Login with the Administrator Credentials for now

Password: **Ch@mpl@1n!22**

* Navigate to the **Server Manager**
* Go to the Dashboard --> Manage --> Add Roles and Features
* Click Next --> Select Role-based or feature-based installation --> Next Until **Server Roles**
* Select **Web Server IIS** --> Add Features --> Role Services
* Check Custom Logging, Logging Tools --> Expand Application Development and check ASP.NET 4.8, CGI, IIS Management Console, IIS Management Scripts and Tools
* Next Until Confirmation --> Select Restart Automatically if required --> Install

Should look like: ![image](https://github.com/user-attachments/assets/1dd16015-c51f-4afc-bf52-6c1abcb560f9)
***

* Now Close Server Manager

## Downloading the necessary programs and files
* **First** let's download MySQL 
* Search mysql into the browser and choose the Installer link
* Change the version to **8.0.x** and then download the bottom link: 
![image](https://github.com/user-attachments/assets/186f028c-73c7-43fa-a088-25dfef981ea2)
***

* **Second** let's download php
* Search php download in a browser and choose the .net link
* Navigate to Windows Downloads
* We're going to choose the **Non Thread Safe (NTS)** option because I'm using **IIS** and **php** for this project

* **Third** let's use this link: **https://aka.ms/vs/17/release/vc_redist.x64.exe** I found in my research
* This is Microsoft Visual C++ Redistributable support downloads

* **Fourth** lets download URL Rewrite
* In the browser go to **iis.net/downloads/microsoft/url-rewrite**
* At the bottom I use the x64 download

## Navigate to **Windows Tools** --> **Internet Information Services (IIS) Manager**
![image](https://github.com/user-attachments/assets/bee7cb79-722a-404d-bca9-76a36dbcc1cb)
***

* Open File Explorer --> Downloads, and all my downloads should be here
* Double-click on the mysql-installer file

## MySQL Installer
* Now I'm going to choose custom to decide what exactly I want in my setup
* I make sure **MySQL Server 8.0.42 - X64** and **MySQL Workbench 8.0.42 - X64** are to be installed: 
![image](https://github.com/user-attachments/assets/b4a8840d-b1c8-4f95-8011-077dce7e305b)
***

* After both of those have completed I eventually setup a strong but memorable Password: (Hint for myself, think ad01 on vSphere)
* Using all of the default settings I should arrive at this screen: 
![image](https://github.com/user-attachments/assets/a218ca29-fc2e-49a6-b754-67ff376da73b)
***

* Before continuing I must provide the credentials that will be required for root privileges: 
![image](https://github.com/user-attachments/assets/eb93e29e-d795-4afe-8101-5d3059286bc9)
***

* Now that the installation is complete MySQL Workbench should boot up on its own: 
![image](https://github.com/user-attachments/assets/ee9dd37d-6426-4fa6-8030-00744f8670a6)
***

## MySQL Workbench
* Since it booted up on it's own I select where it says root and I use the credentials that were just set
* We're going to make a new schema so I select the: ![image](https://github.com/user-attachments/assets/0aae4673-b009-440f-8ef2-3fa93c1d3629) icon
* Name: **wordpress**
* Apply the changes
* Next, I select **Users and Privileges** --> root --> Schema Privileges --> Add entry --> Selected schema: **wordpress**
* Where the privileges are press **Select All** --> Apply

## Configuring php
* In File Explorer after extracting the **php-8.24-nts-Win32-vs16-x64** download, rename the file simply to: **php**
* Move it from the downloads into **Local Disk (C:)**
* Navigate to Settings --> System --> About --> Advanced system settings --> Environment Variables --> Under System Variables choose path and select Edit
* Select New --> Type **c:\php**
* _In File explorer go to view and make sure there's a check in File name extensions_
* Now in the php file, locate php.ini-production and rename it **php.ini**
* Edit in notepad, find and uncomment the following:

**cgi.force_redirect = 0**

**cgi.fix_pathinfo = 1**

**fastcgi.impersonate = 1**

**fastcgi.logging = 0**

**extension=mysqli**

**extension=pdo_mysql**

***

* Back in downloads double click: VC_redist.x64.exe and install it

## Back in IIS
* Navigate to Handler Mappings (same place as fastcgi)
* Add module mapping:
![image](https://github.com/user-attachments/assets/3efa9e03-2da7-4a34-801f-09c0ac5ab37d)
***

* Request Restrictions --> Choose File or Folder
* Go to Default Documents --> Add --> **default.php** and **index.php**
* In FastCGI Settings --> Dounle click php --> Environment Variables click the 3 dots --> Add --> Name: PHP_FASTcgi_MAX_REQUESTS --> Value: 100000
* In Application Pools --> Add Application Pool --> Name: Wordpress
* Set Application Pool Defaults --> Identity, 3 dots --> Custom account, set: 

Username: ComputerName\administrator

Password: Ch@mpl@1n!22

* Go to Default Web Sites --> Basic Settings --> Press Select: Wordpress

## Installing Wordpress
* In Microsoft Edge I search **wordpress download** and select the **.org** link
* Download the latest version --> Go to the file and **Extract All** --> Then I select browse --> **Local Disk (C:)** --> **inetpub** --> **wwwroot**
* Now inside the **wwwroot** file there should be a wordpress file folder that I'm going to open
* I have to locate the **wp-config-sample.php** file and rename it **wp-config.php**
* Then I open the file with Notepad
* I'm only going to edit the database for WordPress (DB_NAME), the database username (DB_USER), and the database password (DB_PASSWORD)
* They should now display the following:
![image](https://github.com/user-attachments/assets/2eb12e4d-56e7-452e-914f-c9f36282d509)
***

* After saving this file, I close it and open the **wp-admin** folder and locate the **install.php** file:
![image](https://github.com/user-attachments/assets/4065b8c8-2431-46b0-b26a-db2f561af41c)
***

* Now that I know it's there I select the **wordpress\wp-admin** part of the path and search **localhost/wordpress\wp-admin/install.php** in my browser
* Since it's successful:

Site Title: Daniel's Website
Username: user
Password: Strong Password

* Install Wordpress

## Binding the Site to HTTPS
* Back in IIS locate --> Click my Computer Name --> Find Server Certificates --> Create Self-Signed Certificate

Frinedly name: WordPressLocalSSL

Select certificate power: Personal

* Now go to My Default Website --> Bindings --> Add

Type: https

IP Address: All unassigned or your specific IP

Port: 443

SSL Certificate: Choose the one I made
***

## Completion Test
[Video 1] https://drive.google.com/file/d/1u52JOV3EvULZciLGXk1sB7v8slij8B_h/view?usp=drive_link

[Video 2] https://drive.google.com/file/d/1_eZkFrZsThIRkUl8-DGNQFZpOG-UqWgb/view?usp=drive_link


# When I was first doing this I received an error code:
![image](https://github.com/user-attachments/assets/68f01ffb-7483-44c6-b81e-d5493ac19ba3)
***

* I was originally under the impression that **MySQL** would be needed for this project because it's the database that stores my site's content and settings
* I didn't know **php** is the code that runs wordpress while **MySQL** is the database that stores the settings.  They rely on each other in this case because without PHP, nothing would be processed or displayed to the user; and without MySQL, there would be no data for PHP to show



# A different error:
![image](https://github.com/user-attachments/assets/6f0d000b-b34c-4e6b-8e2e-53e3919530d0)
***

## Wireshark Capture:
![image](https://github.com/user-attachments/assets/6f22bb66-4fa5-4e91-8861-a58d2854226b)
***


## References
* https://youtu.be/xJMFkKmczlQ?si=TyuJPFh_xsU_HFOM
* https://aka.ms/vs/17/release/vc_redist.x64.exe
* https://youtu.be/n04w2SzGr_U?si=-cZkIGbbsuP2EQPZ
* https://youtu.be/g2noQ2SW-7g?si=HCU1FVjExEdWQuHS
