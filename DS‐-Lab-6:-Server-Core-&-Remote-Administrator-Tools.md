After Powershell command: netsh advfirewall firewall set rule group="Remote File Server Resource Manager Management" new enable=yes

Go to Local Server --> Click File and Storage Services --> Servers --> Right Click it and select File Server Resource Manager

Navigate to Shares --> Right click --> New share --> Next --> Select FS01 and now Next --> Share name: Share --> Next 

On Permissions select --> Customize permissions... --> Choose Share tab --> Add --> Click Select a Principal --> Advanced --> Find now

Navigate to **sales-users** --> OK --> Give full Permissions --> OK --> Remove the everyone Principal --> Apply changes --> OK --> Should look like:
![image](https://github.com/user-attachments/assets/c065324b-144a-4ec0-ac7f-1edbfce1e638)

Back at Permissions Select Next --> Then Create --> Then Close

I could navigate to AD Users and Computers and check to see if alice is in sales-users

Now in wks02 login as alice and right click the windows button in the bottom --> Run --> Open: \\fs01-daniel\share --> OK

Now naviagte to File and Storage Services --> Shares --> Create new Share --> SMB Share Quick then Next --> Select fs01 then next 

Share name: Sales --> Next --> Select Customize Settings --> Share tab --> Add sales-users and give full access --> Remove Everyone