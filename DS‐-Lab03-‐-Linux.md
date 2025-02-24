1. Edit settings change WAN to LAN
2. In dhcp
3. Login to the root with the assigned **username = root** and **password = Ch@mpl@1n!22** (In Canvas) 
4. Type **ifconfig** to check if IP address is assigned

5. Type command **nmtui**

-Select **Edit a connection**

-Select **ens192**

-Navigate to IPv4 and Change it to **Manual by pressing enter**

-Select **Show**

-Input address information

In this case:

-IP and Netmask: 10.0.5.3 /24

-Gateway: 10.0.5.2

-DNS: 10.0.5.5

-Search Domain(s): **daniel.local**

-Make sure there's an **X** in **Automatically Connect**

-Select OK

-Select Back

-Set System Hostname

-In this case: **dhcp01-daniel**

-Select Quit

6. Type ifconfig to see if the connections are up

Should look like -->![image](https://github.com/user-attachments/assets/15148c3c-8136-457b-aea6-707024606240)


_If this fails type command **systemctl restart network**_

7. Type **exit** --> Log back into root
8. To add my info type **useradd daniel**

**-this makes my username = daniel**

9. Type **passwd daniel** and set info (In Phone Notes)
10. Next to gain admin privileges type **usermod -aG wheel daniel**

-Type exit again

11. Type **sudo -i (To go into Root)** --> Retype Password

-If everything is done right **ping google, ad01, and fw01**

## Commands
-**ping -c1 google.com, ping -c1 ad01-daniel, ping -c1 fw01-daniel**
![image](https://github.com/user-attachments/assets/926eb6ed-0952-4c16-beb7-1e22e0f3be35)

***


12. Inside **ad01** use lab 2 to add a PTR record for dhcp01

Now in the Left Side Menu Select: DNS --> Right-click AD01-DANIEL and **select DNS Manager**
***


## Flashback to Lab 2 --> Forward Lookup Zone
First Inside **ad01-daniel.daniel.local** --> Open Forward Lookup Zones Folder --> Select and Open **daniel.local**

Right Click **daniel.local** --> Select **New Host (A or AAAA)** --> Under Name: Type **dhcp01-daniel** --> IP = 10.0.5.3 --> Check **Create associated PTR Record**

# REVERSE LOOKUP IS ALREADY MADE THIS TIME


**Press: 
<img width="25" alt="image" src="https://github.com/user-attachments/assets/f9f2e402-f5e4-4e96-8f43-3a021e6731ec" />
to reload the screen to see --> ![image](https://github.com/user-attachments/assets/f89ac975-f6ee-4fd3-82d1-2e3e0ea2bb39)

-Test this by pinging dhcp01 from wks01

13. Now inside the **adm** version of my wks01 type **ping -n 1 dhcp01-daniel**

-in this case there's a reply from 10.0.5.3 which is the dhcp01 IP address, Should Look Like --> ![image](https://github.com/user-attachments/assets/f6f4be9e-0e2a-47c2-90d7-b4b6e68d69c1)


14. Now **hostname**

-should display wks01-daniel

15. Now **ssh daniel@dhcp01-daniel**

-type yes if the authenticity can't be established

**Note: When you login via SSH or locally, you land in the logged-in users home directory (~).  The pwd command shows you this**

16. 
![Screenshot 2024-09-23 11 06 17 PM](https://github.com/user-attachments/assets/ec2df163-5352-4e5e-95c5-4a1c6b351de7)
![Screenshot 2024-09-23 11 09 24 PM](https://github.com/user-attachments/assets/fd5ad537-83ab-480c-9fe9-6186b0c41533)
![Screenshot 2024-09-23 11 09 55 PM](https://github.com/user-attachments/assets/ca03f887-635e-40d5-9670-436e43d35005)
![Screenshot 2024-09-23 11 10 44 PM](https://github.com/user-attachments/assets/1e5dfe61-af0f-4065-8bac-70ce712f4121)
![Screenshot 2024-09-23 11 11 11 PM](https://github.com/user-attachments/assets/4a4ef78f-3d2d-472d-9485-38788bc23054)

17. Commands in order

-pwd

-cd /home

-ls

-cd ..

-1s 

-ls -l

-man hier (is the description of first level directories)

-cd ~ (stands for change directories)

-pwd

-mkdir sys255 (to create directory)

-cd sys255/ 

-pwd

-yum install -y tree

-sudo yum install tree (elevates priveleges) --> input password for dhcp

-groups (Should display: daniel wheel)

-pwd (just to check where I am)

-sudo -i (to go to root)

-whoami

-pwd (if I want)

-exit

-whoami

-pwd

-history (history | head -n 10/ probably won't work)

18. 

**Note: Hidden Files:  Go to your home directory and do a normal ls.  Follow that by the ls -la command.  This command lists those hidden files**
19. 
![image](https://github.com/user-attachments/assets/a8dd6a8c-f7c1-4572-9221-5b8ea830479a)

20. 
![image](https://github.com/user-attachments/assets/ab3a8507-815c-4f38-8306-b4411e67e900)
