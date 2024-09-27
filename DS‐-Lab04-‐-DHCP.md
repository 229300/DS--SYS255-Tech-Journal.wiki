Start putty

Start iexplorer

(Not sure if necessary go in pcst or whatever and do open dhcp01-daniel)

In putty dhcp01-daniel

Click save

Then load

Them open

Sudo yum install dhcp-server

Sudo -i 

vi /etc/dhcp/dhcpd.conf

![image](https://github.com/user-attachments/assets/f62418de-c3b9-4cb0-9050-548ba01a71f9)


Press esc

Type :wq

Press enter 

![image](https://github.com/user-attachments/assets/60ba1e97-3dd1-47e3-a20b-bd290901bf09)


Check status by: systemctl status dhcpd (in root)

![image](https://github.com/user-attachments/assets/05102050-5838-42b8-8e69-39055a303e0a)


Enable service: systemctl enable dhcpd

![image](https://github.com/user-attachments/assets/2d7a5073-29fc-4aaf-bff5-4cd55f11edeb)


type firewall-cmd --list-all

![image](https://github.com/user-attachments/assets/f203ea15-4b78-4b39-b173-31437e3eea81)


**PERMANENT**

Type firewall-cmd --add-service=dhcp --permanent 

And firewall-cmd --reload

And firewall-cmd --list-all


![image](https://github.com/user-attachments/assets/3ec4e516-5316-4e83-a569-677457b2d88a)



Whoami 

Exit

Whoami

Exit to close putty

Now become a privileged user on wks01 for dynamic addressing instead of static --> **In adm account**

Control panel 

Network and stuff

Ethernet 

You know the drill

![image](https://github.com/user-attachments/assets/4be13e83-f3ca-4e71-ac94-bb3f482e15d5)


ipconfig /all


![image](https://github.com/user-attachments/assets/07db0d4c-7177-4347-a57b-1114f6b7490e)


DHCP Discover- The client sends a dhcp discover message to locate available dhcp servers on the network (braodcast to local network)

DHCP Offer- After receiving the discover message one oor more dhcp servers respond with an offer message which includes an avialable IP address.

DHCP Request- the client receives the dhcp offer and selects one.  It then sends a dhcp request back to the chosen dhcp server to request the offerend IP address.

DHCP Acknowledgment (ACK)- The DHCP server receives the request and sends back a DHCP acknowledgment message confirming the assignment of the IP address.