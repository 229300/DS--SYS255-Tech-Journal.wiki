Edit settings change WAN to LAN

In web01

Login to the root with the assigned username = root and password = Ch@mpl@1n!22 (In Canvas)

Type ifconfig to check if IP address is assigned

Type command nmtui

-Select Edit a connection

-Select ens192

-Navigate to IPv4 and Change it to Manual by pressing enter

-Select Show

-Input address information

In this case:

-IP and Netmask: 10.0.5.10 /24

-Gateway: 10.0.5.2

-DNS: 10.0.5.6

-Search Domain(s): daniel.local

-Make sure there's an X in Automatically Connect

-Make sure there's an X in Require IPv4 addressing for this connection

-Select OK

-Select Back

-Set System Hostname

-In this case: web01-daniel

-Select Quit

Type ifconfig to see if the connections are up

_If this fails go to vsphere and Restart Guest OS_

Type exit --> Log back into root

To add my info type useradd daniel

-this makes my username = daniel

Type passwd daniel and set info (In Phone Notes)

Next to gain admin privileges type usermod -aG wheel daniel

-Type exit again

Type sudo -i (To go into Root) --> Retype Password

## With Connections Up
Go into vim via web01, so inside my user root type: **sudo vi /etc/ssh/sshd_config**

Should look like: ![image](https://github.com/user-attachments/assets/5a11dea8-733b-4ff4-a7f0-581d2db2d4e8)

(Navigate vim using the arrow keys) --> Scroll down to **Authentication** --> PermitRootLogin: Change it from yes to no

So type I (to enter insert mode) --> Edit the yes to **no** --> Press esc to exit insert mode --> Type :wq to save it

Now we have to restart sshd ## This didn't work for me bc the connection wasn't up

Inside ad02 use lab 2 to add a PTR record for dhcp01
Now in the2 Left Side Menu Select: DNS --> Right-click AD02-DANIEL and select DNS Manager

## Flashback to Lab 2 --> Forward Lookup Zone
First Inside ad02-daniel.daniel.local --> Open Forward Lookup Zones Folder --> Select and Open daniel.local

Right Click daniel.local --> Select New Host (A or AAAA) --> Under Name: Type web01-daniel --> IP = 10.0.5.10 --> Check Create associated PTR Record

# REVERSE LOOKUP IS ALREADY MADE THIS TIME

Everything should look like this after pressing the reload: ![image](https://github.com/user-attachments/assets/2c893c4e-35c0-4ced-990b-11d218637a9f)

-Test this by pinging web01 from wks02

**Now inside the adm version of my wks01 type ping -n 1 web01-daniel or nslookup web01-daniel**

Should display the yellow box **not** the red: ![image](https://github.com/user-attachments/assets/05454f50-4261-4434-bc69-536259dccf2f)

## In web01
Type: sudo systemctl restart sshd --> Then check status sudo systemctl status sshd --> sudo yum install httpd -y (or with no -y all it does is automatically select yes when downloading)

Looks like: ![image](https://github.com/user-attachments/assets/0b3620ad-22c7-44e6-9af4-ade24936e851)

Now type: sudo systemctl start httpd 

sudo systemctl enable httpd (should display Created Skylink)

sudo firewall-cmd --permanent --add-service=http

sudo firewall-cmd --permanent --add-service=https

sudo firewall-cmd --permanent --reload

sudo systemctl status httpd

Navigate to wks02: Open Google Chrome --> Type hhtp://web01-daniel/

sudo rm /etc/httpd/conf.d/welcome.conf

