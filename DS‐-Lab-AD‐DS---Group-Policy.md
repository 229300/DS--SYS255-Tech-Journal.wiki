On ad02 VM --> Server Manager --> Tools --> Active Directory Users and Computers

Open and Right Click **daniel.local** --> Select New --> Organizational Unit

I'm going to create **1** named: **SYS255**

Now I add **3** child Organizational Units named: **Accounts, Computers, Groups**

## Create Users and Groups
Within SYS255\Accounts OU Create New Users by **Right Clicking Accounts** --> New --> User --> **Alice, Bob, and Charlie**

First name: alice --> User logon: alice (Uncheck **must change password at next logon** and check password never expires like normal)

First name: bob --> User logon: bob

First name: charlie --> User logon: charlie

Should look like--> ![image](https://github.com/user-attachments/assets/3dcec0fc-e3ac-49a0-ade0-7e92cd298ab6)

Drag **WKS01** from the **daniel.local\Computers** Folder to the **SYS255\Computers OU**

(This allows us to treat SYS255\Computers OU differently)

Should look like--> ![image](https://github.com/user-attachments/assets/af5e50ed-5cbc-4f73-a839-5e43ea8d5415)

Within the **SYS255\Groups OU**, add a **global security** group called **custom-desktop** with users Alice and Bob **(not Charlie)** as members

Right Click Groups --> New --> Group --> Select Global and Security --> Group name (both): **custom-desktop**

Right Click custom-desktop --> Properties --> Members --> Add --> type alice --> Check names --> Now bob --> Check names --> Apply

Should look like--> ![image](https://github.com/user-attachments/assets/e2b81b5e-080a-460c-963b-2d3327783a06)

**Teacher Note**:![image](https://github.com/user-attachments/assets/ece22c86-e77e-4819-810c-c866ce3fdfdb)

## Group Policy - User
Server Manager --> Tools --> Group Policy Management

Get the screen here:![image](https://github.com/user-attachments/assets/d3ec9528-2bd1-4d3a-b643-4d9246e9eff0)


![image](https://github.com/user-attachments/assets/4e6cf9b7-af10-46cf-8919-ec025d8c02c8)

## Creating a User Policy
Select the SYS255 OU and Right Click --> Group policy object (GPO) --> Named: **sys255-desktop**

(Might delete) Once created, right click on the object and select Edit

**Add the custom-desktop group created earlier to the Security Filter**

So Open SYS255 Folder and select sys255-desktop --> Add --> Type **custom-desktop** --> Check names --> Press Ok

**Remove Authenticated Users** so select it and press Remove --> Ok

**Now I add Domain Computers to Security Filtering** --> Add --> Type **Domain Computers** --> Check names

Should look like--> ![image](https://github.com/user-attachments/assets/72b53ce2-29b3-4c57-8b06-14b6e3c9c1a0)

Select the **Delegation Tab** --> Advanced... --> Select Domain Computers --> **Check Deny Group Policy** instead of Allow --> Apply

Should look like:
![image](https://github.com/user-attachments/assets/6d674332-d51e-4a57-88f6-45faf83dceae)

**Teacher Note: Remember: COMPUTER settings are applied when workstations turn on, where USER settings apply after users login.**

Select **Scope Tab** --> Right click **sys255-desktop** --> Select edit --> This opens Group Policy Management Editor

## Nuking the Recycle Bin
Open **User Configuration** --> Open Policies Folder --> Open Administrative Templates --> Select **(not open)** Desktop Folder

Locate: Remove **Recycle Bin icon from desktop** and **click Edit policy setting**

Should look like -->![image](https://github.com/user-attachments/assets/5cb08649-8267-4440-a67a-7764f48ff6af)

Select **Enable** --> Click Apply --> Ok --> Close the Group Policy editor

# Deliverables
