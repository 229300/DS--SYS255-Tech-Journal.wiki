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

## Currently my local host looks like: 
![image](https://github.com/user-attachments/assets/ab29bd8a-b145-41aa-bb72-02340b7171d8)
***


* Now back inside **wwwroot**, Right Click and Create a new Text Document --> Open it 
* Inside the Notepad doc type something like: 
![image](https://github.com/user-attachments/assets/ea6f2932-d4ef-4db0-ab65-283918cc60dc)
***
Save as, with the filename: **index.html**

* Navigate back to Default Web Site --> Double Click Default Document --> Locate our **index.html** (not index.htm)
* Select Move up on the right side until inxed.html is at the top:
![image](https://github.com/user-attachments/assets/1ef8d84b-3f75-4026-9170-74070ed3952e)
***
* Close Internet Information Services (IIS) Manager
* In wwwroot a **web.config** CONFIG File should be there now:
![image](https://github.com/user-attachments/assets/694b0639-8be2-41bf-b9be-53a6116d121f)
***

* After reloading the localhost it should now display what I typed in the .html Text File:
![image](https://github.com/user-attachments/assets/7c1f0fcf-f4fb-41da-9f95-7dc9a823d16f)

## I have now successfully setup my own localhost


## Now it's time to download MySQL because it is the database that WordPress will use to store my website's content and settings
* In Microsoft Edge I simply type: mysql --> Then I navigate to the: MySQL Community Server link

* Choose the **8.0.42** version and the Operating System: Microsoft Windows

* Select Go to Download Page and select the link on the bottom, looks like: 
![image](https://github.com/user-attachments/assets/186f028c-73c7-43fa-a088-25dfef981ea2)
***

* Once downloaded I navigate to the folder --> I right click and **Install** MySQL
* When I chose my setup type I chose Custom so I could specifically install what I wanted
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

* I now select **Local instance MySQL80**, type the root password, and have now successfully logged into the Workbench
* Next, I navigate to the **MySQL 8.0 Command Link Client**, using Windows Search, and run it
* After logging in using my root password I type the following commands outlined in red:
![image](https://github.com/user-attachments/assets/e6936f47-5b1f-4c01-98e6-580f6448476b)
***

## Installing Wordpress
* In Microsoft Edge I search **wordpress download** and select the **.org** link
* Download the latest version --> Go to the file and **Extract All** --> Then I select browse --> **Local Disk (C:)** --> **inetpub** --> **wwwroot**
* Now inside the **wwwroot** file there should be a wordpress file folder that I'm going to open
* I have to locate the **wp-config-sample.php** file and rename it **wp-config.php**
* Then I open the file with Notepad
* I'm only going to edit the database for WordPress (DB_NAME), the database username (DB_USER), and the database password (DB_PASSWORD)
* They should now display the following:
![image](https://github.com/user-attachments/assets/d6b9e106-07a4-4582-be63-90b81a1638bc)
***

* After saving this file, I close it and open the **wp-admin** folder and locate the **install.php** file:
![image](https://github.com/user-attachments/assets/4065b8c8-2431-46b0-b26a-db2f561af41c)
***

* Now that I know it's there I select the **wordpress\wp-admin** part of the path and search **localhost/wordpress\wp-admin/install.php** in my browser

# When I was first doing this I received an error code, now let's find the issue:
![image](https://github.com/user-attachments/assets/68f01ffb-7483-44c6-b81e-d5493ac19ba3)
***

* I was originally under the impression that **MySQL** would be needed for this project because it's the database that stores my site's content and settings
* I didn't know **php** is the code that runs wordpress while **MySQL** is the database that stores the settings.  They rely on each other in this case because without PHP, nothing would be processed or displayed to the user; and without MySQL, there would be no data for PHP to show

## So my next step... Download and Install PHP
* In my browser I now type, php download and choose the **php.net** link
* I select the lates version of Windows Downloads --> And then download the Non Thread Safe (NTS) Zip file --> Navigate to the folder and extract it
* Rename the file by deleting everything after the version number, in my case it is **php-8.4.6-nts**
* I drag this newly named file to my Local Disk (C:) Drive:
![image](https://github.com/user-attachments/assets/31db15b3-08d8-4f51-9c0f-05ad63475dba)

***

* Now that I am inside my C Drive I have to open my php folder, and in the address bar above I copy the path:
![image](https://github.com/user-attachments/assets/2579d461-f375-44ca-811a-6478e1c5cad5)
***

* Now in Windows Search I type: Variable --> And I open **Edit environment variables for your account** --> Select **Environment Variables**
* Under system variables --> Path --> Edit --> New --> Paste the copied path:
![image](https://github.com/user-attachments/assets/92a7d335-2425-4df1-a549-050f0daf40d2)
***


* To test the success of PHPs downloading I open Command Prompt and type: **php -v**:
![image](https://github.com/user-attachments/assets/5420e3d1-4320-4567-8d3c-29e4ceb9b0e8)
***

# Before this success I ran into another issue, my command wasn't outputting the correct response, there was an error.  To fix it I had to...

## Installing the correct Visual C++ Redistributables
* The link to download and install the aforementioned redistributables is: https://aka.ms/vs/17/release/vc_redist.x64.exe
* After running the installer successfully I go back in to repair it just in case
* I reboot my Windows Server and type **php -v**, and I get the desired response

## Installing FastCGI
* Open Server Manager
* Click “Add roles and features”
* Click Next through the prompts until you reach “Server Roles”
* Under Web Server (IIS) --> Web Server --> Application Development --> Check: CGI
* Click Next --> Install

## Back to IIS Manager
* I select my ad01 --> and Select FastCGI --> Add
* Type my php path:
![image](https://github.com/user-attachments/assets/e3c6e3a6-b9d1-4dd9-acb0-f330c4fdc993)
***

* Navigate to Handler Mappings (same place as fastcgi)
* Add module mapping:
![image](https://github.com/user-attachments/assets/67e752c3-10c7-48d0-819a-2f6f3d9bc8f4)
***

* 

# A different error:
![image](https://github.com/user-attachments/assets/6f0d000b-b34c-4e6b-8e2e-53e3919530d0)
***

* 



## References
* https://youtu.be/xJMFkKmczlQ?si=TyuJPFh_xsU_HFOM
* https://aka.ms/vs/17/release/vc_redist.x64.exe
* https://youtu.be/n04w2SzGr_U?si=-cZkIGbbsuP2EQPZ
* https://youtu.be/g2noQ2SW-7g?si=HCU1FVjExEdWQuHS
