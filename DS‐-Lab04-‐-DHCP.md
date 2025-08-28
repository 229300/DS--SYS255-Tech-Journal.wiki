Inside ad01 naviagte to **Server Manager** and Disable IE Security Config for

Navigate to **iexplore** in Windows Search --> Open File Location --> Drag it to desktop and run it

Go to google inside iexplore --> type download putty --> chiark link

Download 64-bit x86

Back to Windows Search --> Open Putty

Type **dhcp01-daniel** in both red boxes

![image](https://github.com/user-attachments/assets/fa451a71-5b4b-4e91-9868-e129806f4ddf)

Click save

Then load

Then open

Type **dhcp username**: daniel --> Type **dhcp password**: (In Phone Notes)

**Quick Check**:
![image](https://github.com/user-attachments/assets/89a30fda-1909-49b7-8e8b-8c7c64e2fedd)


Type: sudo yum install dhcp-server (i also did sudo yum install dhcp-client)

Sudo -i (to go into root briefly)

vi /etc/dhcp/dhcpd.conf

Type **i** to start in vim



![image](https://github.com/user-attachments/assets/a9e4d61f-a7d7-4c1f-9697-a4d4c0e1fa84)

Press esc

Type :wq

Press enter 

Type in root: systemctl start dhcpd

![image](https://github.com/user-attachments/assets/60ba1e97-3dd1-47e3-a20b-bd290901bf09)


Check status by: systemctl status dhcpd (in root)


Should look like: ![image](https://github.com/user-attachments/assets/7e2ef29f-9740-48e9-b3be-1b69462d2b9d)

## Forgetting to enable a service to start on boot will cause the service to fail when the system is rebooted.  Remember this if a service worked fine one day and does not after a reboot

Enable service: systemctl enable dhcpd

Should look like: 
![image](https://github.com/user-attachments/assets/bb757dea-bd52-4f51-86d4-768a152878ad)

## The DHCP server will not work until we enable the firewall


## **PERMANENT**

Type firewall-cmd --add-service=dhcp --permanent 

And firewall-cmd --reload

And firewall-cmd --list-all


Should look like:
![image](https://github.com/user-attachments/assets/43649914-8d6e-42de-92f0-15585c2318c2)


Whoami 

Exit

Whoami

Exit to close putty

Now become a privileged user on wks01 for dynamic addressing instead of static --> **In adm account**

Control panel 

Network and share

Ethernet 

You know the drill

Should look like:
<img width="401" alt="image" src="https://github.com/user-attachments/assets/a555f072-0bf4-4082-bc91-2749ed20ee70" />

## Deliverables:

1. Open Powershell --> ipconfig /all

Should look like:
![image](https://github.com/user-attachments/assets/6a99a15f-bd15-4653-973d-205ef5fe5283)

2. Go back into putty via ad01 

### Type: sudo journalctl | grep wks01-daniel
Should look like:
<img width="803" alt="image" src="https://github.com/user-attachments/assets/5d753329-911a-4676-9f65-5d3e087a14f2" />

IGNORE: ORIGNAL COMMAND DOES NOT WORK FOR ME: sudo cat /var/log/messages | grep wks01-daniel

3. Go to wireshark and start a capture

Release the current DHCP release using the following command: **ipconfig /release**

Then type: **ipconfig /renew**

Now: **ipconfig /all**

Should look like: 
<img width="406" alt="image" src="https://github.com/user-attachments/assets/4a223798-d076-49eb-adb5-b90c8049a7ca" />

<img width="580" alt="image" src="https://github.com/user-attachments/assets/fcfb47c9-d544-420c-995e-4da4faffa8e1" />

Then stop the capture, should look like:
![image](https://github.com/user-attachments/assets/787a2502-7d18-44af-ad0c-27cfed38f2a3)

4. (go back in to putty via ad01 --> login to root: sudo -i --> type: vi /etc/dhcp/dhcpd.conf (back into the text editor)

Add lease changes before **range 10.0.5.100 by typing --> **default-lease-time 3600;** and **max-lease-time 14400;**

Should Look Like:
![image](https://github.com/user-attachments/assets/a633def5-a6f2-40d2-8592-6a819f3eb9d9)


Now: esc --> :wq enter --> Type: systemctl restart dhcpd --> systemctl status dhcpd (to make sure things are up)

Open Powershell and type: **ipconfig /release**

Then type: **ipconfig /renew**

Now: **ipconfig /all**

Looks like:
![image](https://github.com/user-attachments/assets/8a455846-1673-4c23-80dd-6ce940744605)



DHCP Discover- The client sends a dhcp discover message to locate available dhcp servers on the network (braodcast to local network)

DHCP Offer- After receiving the discover message one oor more dhcp servers respond with an offer message which includes an avialable IP address.

DHCP Request- the client receives the dhcp offer and selects one.  It then sends a dhcp request back to the chosen dhcp server to request the offerend IP address.

DHCP Acknowledgment (ACK)- The DHCP server receives the request and sends back a DHCP acknowledgment message confirming the assignment of the IP address.
***
[Systemd Cheat Sheet](https://www.linux.com/training-tutorials/understanding-and-using-systemd/)

[Vi / Vim Cheat Sheet (Ctrl F: Exiting)](https://vim.rtorr.com/)