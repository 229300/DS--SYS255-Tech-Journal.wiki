I got stumped at the part of the lab where the instructions said to create a new PTR record from the A record by "unchecking, applying checking the update PTR record check box, and re-applying fw01s properties.  I was able to reapply the properties for fw01 but it a bit for me to figure how to apply them to ad01.  And there also being multiple **ad01-daniel.daniel.locals** helped add a little confusion.  But I eventually figured it out by right clicking the original ad01-daniel.daniel.local and going to properties, all I saw was the IP address. Then I simply navigated to my **Forward Lookup Zones** folder, went to properties, checked the **Update associated pointer (PTR) record** box, and applied the update.  This lad took a very long time even though it wasn't entirely difficult.  I realized that ad01 VM can access the server manager easier than the wks01 VM.

***
# **NEW**

Make sure I can ping champlain.edu via the default gateway --> ping google.com

Edit settings for **ad01** by making **Network Adaptor 1** LAN --> Power On --> Inside ad01


**Administrator password I provide for ad01's local administrator will be the same as Domain Administrator's password**

Navigate to **Server Manager**

Select **Local Server**

_**Another way to change Ethernet adapter options for IPv4 properties is via the network icon on the bottom-right in the task bar**_

![image](https://github.com/user-attachments/assets/935d67f6-7960-497c-90c9-26126f5fa57e)

Select Network and Internet Settings --> Select Ethernet --> Change Adaptor Settings --> Ethernet0 --> Properties --> IPv4

Select Use the following IP address (I've done this before)
***

IP Address: 10.0.5.5

Subnet mask: 255.255.255.0

Gateway: 10.0.5.2 **(Make sure fw01 is running)**

Preferred DNS: 10.0.5.2
***

## **Time to set Computer Name and Time**

Select Computer Name --> Rename --> ad01-daniel --> Restart VM

After Reboot it will prompt **Ctrl + Alt + Delete** --> Navigate to top right of VM corner and press **Send Ctrl + Alt + Delete**

Use Password I made to open it (In my phone Notes)

Should Look like: 
![image](https://github.com/user-attachments/assets/fb47a85e-6129-4f54-a68c-b17069daa4bf)

To make sure the name changed and everything is connected: Open Powershell As Admin--> type whoami --> ping google.com

## **Installing ADDS Role**

Back to Server Manager --> Navigate to top right, Select Manage --> Select Add Roles and Features

Navigate to **Next** (If the screen is still messed up **tab** until you get there and **press enter**

Check **Active Directory Domain Services** --> Add Features

Navigate to **Confirmation** --> Select **Restart the destination server automatically if required** --> Select YES

Again Press **tab** a couple times, then **enter** until the Installation starts

## **Promotion**

After Intsallation completes select **Promote this server to a Domain Controller**

Time to Add an New Forest

So Select Add a New Forest and name it: **daniel.local**

Press **tab** until I find next or Select **Doman Controller Options**

Enter a DSRM Password: (In phone Notes)

Press **tab** until next (there is a back option now so one more should be on Next)


**Not Imperative but extra teacher info:
<img width="657" alt="image" src="https://github.com/user-attachments/assets/2392c6bb-5278-46ce-875c-2337d8346706" />**

Next again --> **NetBIOS name should be: DANIEL** --> Click Next until Installation Begins --> Reboot

## DNS
Sign in to DANIEL\Administrator: (Password in Phone Notes)

The DNS server should now point to **127.0.0.1 -->
<img width="399" alt="image" src="https://github.com/user-attachments/assets/0308eb13-2894-47f6-9ec8-074b55dc03ee" />
(which is the local loopback adapter for ad01, so it’s pointing back to itself), and DNS queries not handled locally are forwarded to fw01 which will in turn forward to its DNS Server.**

Navigate to Powershell (Should go straight to Admin Mode)

Type hostname: **ad01-daniel** --> Type ping 10.0.5.2: **Successful Ping** --> Type ping fw01-daniel: **Could not Find**

## DNS Manager
Back to Server Manager --> Select **Tools** --> DNS

Now in the Left Side Menu Select: DNS --> Right-click AD01-DANIEL and **select DNS Manager**

## Forward Lookup Zone
First Inside **ad01-daniel.daniel.local** --> Open Forward Lookup Zones Folder --> Select and Open **daniel.local**

Right Click **daniel.local** --> Select **New Host (A or AAAA)** --> Under Name: Type **fw01-daniel** --> IP = 10.0.5.2 --> Check **Create associated PTR Record**

# LEADS TO ERROR MUST DO REVERSE LOOKUP FIRST
**We cannot get a hostname by IP address until we create a reverse lookup zone.**

_Teacher's Note: Add a reverse primary lookup for all IP addresses in the 10.0.5.0/24 Network by selecting the New Zone options from the right-click context menu as shown below.  **Use the defaults**, and add a **Network ID for 10.0.5.**_

## Reverse Lookup Zone
Right Click **Reverse Lookup Zone** and Select **New Zone** --> Use Defaults --> Network ID = 10.0.5 --> Next until Finish

Now back in **daniel.local** under **Forward Lookup Zone** go into the properties of fw01 and ad01

Redo the PTR record from the A record of **fw01-daniel** and **ad01-daniel** by unchecking then re-checking the update PTR record check box, and re-applying fw01's properties

**Press: 
<img width="25" alt="image" src="https://github.com/user-attachments/assets/f9f2e402-f5e4-4e96-8f43-3a021e6731ec" />
to reload the screen to see --> <img width="740" alt="image" src="https://github.com/user-attachments/assets/77735fbd-632b-45cc-93a9-f33e3f0c5c2c" />**

## Create Named Domain Users on ad01
Time to create **a named domain administrator account and a named non-privileged user account**

Back to **Server Manager** --> This time on the Left Side Menu select **AD DS** --> Right Click AD01-DANIEL and select **Active Directory Users and Computers**

In **daniel.local** Navigate to **Users** and Right Click --> **New** --> **User** 

**This user (daniel.scott-adm) will be a Domain Administrator and will have a distinct suffix (ADM) to show this**

**Should look like --> <img width="437" alt="image" src="https://github.com/user-attachments/assets/ef8f92ff-bc33-4073-86e8-15dfe8ce7133" />**

Click Next --> Input Password (In Phone Notes) --> Check **Password Never Expires** --> Finish

Now **add this New User to the Domain Admins Group**

Click Users --> Find the account I just made --> Right Click --> Add to a group --> Type Domain Admins --> Check Names

**Should Look Like --> <img width="464" alt="image" src="https://github.com/user-attachments/assets/57c573fd-9a10-46c7-8c76-cdbdff04b5a0" />**

Now I create a non-privileged account **(Skip the addition to Domain Admins)** for user daniel.scott

**Should Look Like --> 
<img width="441" alt="image" src="https://github.com/user-attachments/assets/daf7feb5-0a74-45be-a747-0b7016300335" />**

Click Next --> Input Password (In Phone Notes) --> Check **Password Never Expires** --> Finish

## Preparing wks01 to join daniel.local
Time to set wks01's DNS to 10.0.5.5 (ad01's address), since my DNS has those 2 new A and PTR records created earlier

<img width="591" alt="image" src="https://github.com/user-attachments/assets/fc5661b2-f497-49eb-8f3d-087e143d76cc" />

Now open wks01 --> Navigate to Ethernet0 IPv4 Properties --> Change Preferred DNS from **10.0.5.2 to 10.0.5.5**

Now to do some tests (I cannot ping by the unqualified "fw01" hostname because we are not a domain joined system yet nor do we have a DNS suffix configured for daniel.local on wks01)

Open Powershell --> Run the following Commands, Should Look Like --> <img width="860" alt="image" src="https://github.com/user-attachments/assets/97c100b5-3ffd-4936-88be-acfcd66d3105" />

Now to ping the Domain itself, Should Look Like --> <img width="398" alt="image" src="https://github.com/user-attachments/assets/740ba951-6475-4f11-b001-4be846def1d6" />

## Joining WKS01 to your new domain
In wks01 still navigate to **Control Panel** --> System and Security --> System --> Change Settings --> Change --> Select Domain

Type: daniel

Username = daniel.scott-adm

Password = (In Phone Notes)

**Should be notified of being welcomed to the Domain**

Now I am prompted to restart my wks01 and I will do so now

Log back into wks01, daniel.scott-loc account **(Password In Phone Notes)**
***
