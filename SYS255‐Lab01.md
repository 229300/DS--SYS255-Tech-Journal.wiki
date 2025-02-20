I was unfamiliar with a lot of things in this lab.  In my experience with Vsphere, it was already pre-setup and all I had to do was power on the VM and launch the Web Console.  I learned how to navigate to the settings of all 4 VMs and edit them.  

Inside the fw01 VM, I have to make sure the first network adaptor is connected to the WAN and the second is connected to the LAN.  Essentially, this will cable your firewall VM’s 2 network adapters.  Inside of the VM I have to configure the MAC address interfaces for the WAN and LAN.  I set up em0 for the WAN and em1 for the LAN MAC.  Next the IP addresses are set up.  A part I messed up was when I forgot to set the **upstream gateway** as **10.0.17.2**.  So even after completing everything else successfully, I wasn't able to **ping -c 1 champlain.edu**.  I also slipped up because instead of simply typing **10.0.5.2** I tried to go to pfsense and type it in that browser.

***

**New**

Edit Settings for fw01 --> Network Adaptor 1 = WAN

Network Adaptor 2 = daniel.scott LAN

Boot Up --> Assign Interfaces --> WAN is associated with first interface/ adaptor

LAN is associated with 2nd interface/ adaptor

**Do Not configure VLANs, Do Not use DHCP, Only WAN has Upstream in LAN I'm the upstream, 24 bit subnet mask, No IPv6, Use the gateway as your IPv4 name server**

WAN = em0 --> LAN = em1

WAN = 10.0.17.113 --> LAN = 10.0.5.2 --> **WAN ONLY** Upstream = 10.0.17.2

**Open File Explorer --> Right-click on “This PC” --> Click “Properties” --> Click on “Change Settings” --> Click “Change” next to “To rename this computer…” --> Then type: wks01-yourfirstname --> Check “firstname” to your real first name.**

![image](https://github.com/user-attachments/assets/9b4bd7d0-f900-481e-9dbb-2f0c15f8efd9)


In Windows Search:

type lusrmgr.msc

Under Administrator --> Navigate to New User

Username and Fullname --> daniel.scott-loc

Description = New Local Admin Acct --> Password never expires

Right click account I just made --> type this exactly --> wks01-daniel\Administrators

Check Names --> Apply --> logout then log back in

**back to lab**

do **whoami** command to check

Navigate to **Control Panel**

The Network and Sharing Center --> Ethernet0 --> Properties --> IPv4 Properties

Select Use the following IP address (to be able to input info):

IP address = 10.0.5.100

Subnet Mask = 255.255.255.0

Default Gateway = 10.0.5.2

**Preferred DNS Server** = 10.0.5.2 --> Select OK

**fw01 gui configuration**

Navigate to pfsense via wks01

Open Google Chrome --> Type 10.0.5.2

Username = admin --> Password = pfsense

Next --> Next --> **leave the setting checked to override the DNS server on PPP/WAN**

Hostname: fw1-daniel

Domain: daniel.local

Primary DNS: 8.8.8.8

Secondary DNS: 1.1.1.1

Time Server Info = Next

Configure WAN Interface --> Scroll down to **RFC1918 Networks** and uncheck it

Set Admin WebGUI Password --> Next --> Finish

***
**Deliverables** 

In fw01 type **8** to enter the **shell**

1. **ping -c 1 champlain.edu** --> exit to leave shell mode

Go to wks01 --> powershell

2. whoami --> hostname --> ping -n 1 google.com --> ipconfig /all

3. Google chrome --> champlain.edu

4. CMD --> tracert champlain.edu --> capture hops 1-3

