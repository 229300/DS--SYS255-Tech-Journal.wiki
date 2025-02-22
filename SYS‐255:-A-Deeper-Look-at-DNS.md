## Install Wireshark
Inside wks01: Login as my **Domain Admin User** 

Username = **daniel.scott-adm@daniel**

Password = (In Phone Notes)

Download **Wireshark** via Google Chrome --> Save it as Desktop Icon --> Open it

Open CMD as an Administrator --> Release any Cached DNS Records via **ipconfig /flushdns** command
***

## Now Start a Capture and execute these 3 Cases

Use Case 1:  Ping a non-existent site: **ping daniel_abc.edu**

Use Case 2:  Ping an existing local host: **ping fw01-daniel**

Use Case 3:  Ping an existing remote site: **ping champlain.edu**

## Important Command
nslookup -type=soa champlain.edu **(anything I can ping)**

## Important Screenshot/Link: [Authoritative Link](https://www.baeldung.com/cs/dns-authoritative-server-ip)
<img width="1011" alt="image" src="https://github.com/user-attachments/assets/a6b9d9a3-a1ed-4289-a530-1749354b5840" />


## Types of DNS Records
AAAA- An IPv6 Address Record, this DNS Record maps a domain name to an IPv6 address, like an A Record does for IPv4.

MX- The Mail Exchange Record specifies any mail servers responsible for receiving email messages in a domain.

NS- The Name Server Record specifies the Authoritative Name Servers for a domain (ns1.google.com or ns2.google.com)

SOA- The Start of Authority Record provides administrative information about a zone such as: primary name server, email of the domain administrator, serial number, and refresh, retry, and expiration times.

CAA- The Certification Authority Authorization Record specifies which Certificate Authorities (CAs) are allowed to issue SSL/TLS certificates for a domain

CNAME- Canonical Name Record means the 1st domain acts a nickname or alternative name for the 2nd domain, instead of pointing to an IP address the 1st domain refers to another (true) domain name which will resolves to an IP address.

A- The Address Record maps a domain name to an IPv4 address.

PTR- The Pointer Record resolves an IP address to a domain name (reverse lookup).  Often used for reverse DNS lookups.