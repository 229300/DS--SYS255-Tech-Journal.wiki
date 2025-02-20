I got stumped at the part of the lab where the instructions said to create a new PTR record from the A record by "unchecking, applying checking the update PTR record check box, and re-applying fw01s properties.  I was able to reapply the properties for fw01 but it a bit for me to figure how to apply them to ad01.  And there also being multiple **ad01-daniel.daniel.locals** helped add a little confusion.  But I eventually figured it out by right clicking the original ad01-daniel.daniel.local and going to properties, all I saw was the IP address. Then I simply navigated to my **Forward Lookup Zones** folder, went to properties, checked the **Update associated pointer (PTR) record** box, and applied the update.  This lad took a very long time even though it wasn't entirely difficult.  I realized that ad01 VM can access the server manager easier than the wks01 VM.

***
**NEW**

Make sure I can ping champlain.edu via the default gateway --> ping google.com

Edit settings for **ad01** by making **Network Adaptor 1** LAN --> Power On --> Inside ad01


**Administrator password I provide for ad01's local administrator will be the same as Domain Administrator's password**

Navigate to **Server Manager**

Select **Local Server**

_**Another way to change Ethernet adapter options for IPv4 properties is via the network icon on the bottom-right in the task bar**_

![image](https://github.com/user-attachments/assets/935d67f6-7960-497c-90c9-26126f5fa57e)

Select Network and Internet Settings --> Select Ethernet --> Change Adaptor Settings --> Ethernet0 --> Properties --> IPv4

Select Use the following IP address (I've done this before)

IP Address: 10.0.5.5

Subnet mask: 255.255.255.0

Gateway: 10.0.5.2 **(Make sure fw01 is running)**

Preferred DNS: 10.0.5.2

**Time to set Computer Name and Time**

Select Computer Name --> Rename --> ad01-daniel --> Restart VM

After Reboot it will prompt **Ctrl + Alt + Delete** --> Navigate to top right of VM corner and press **Send Ctrl + Alt + Delete**

Use Password I made to open it (In my phone Notes)

Should Look like: 
![image](https://github.com/user-attachments/assets/fb47a85e-6129-4f54-a68c-b17069daa4bf)
