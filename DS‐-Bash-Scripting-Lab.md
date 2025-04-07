From wks02 login to PuTTy

Where it says hostname or IP address: 10.0.5.10

Other box: web01-daniel

login as: **daniel**

Password: (In phone notes)

Go into root type: sudo su --> retype same password


From ad02 SSH into web01

**sudo su** again

On ad02 type exit to renenter **Administrator mode**

Type: Write-Host ; Write-Host "Who is logged in atm?" ; whoami ; Write-Host ; echo "Which OS is this one atm?" ; hostname ; Write-Host

Go back into ssh web01-daniel

Type: ssh daniel@web01-daniel

sudo su

Type: echo ; echo "What is the version of bash ATM?" ; bash -version | grep version ; echo ; echo "Where is BASH's file path?" ; which bash ; echo

Type: echo $PATH --> Type: env --> exit

Type: echo $PATH --> cd /usr/share/firewalld --> cd - --> pwd --> history

_sudo yum install firewalld just in case_

Navigate to PuTTY via wks02 (I don't think it matters)

Type: vi info.sh

Type i (to enter insert mode)

Contents of File: ![image](https://github.com/user-attachments/assets/9a47910c-37d5-4fe2-bab3-e9192699758f)

Type esc (to leave insert mode) --> :wq (save and exit)

Type **bash info.sh**

Should display: ![image](https://github.com/user-attachments/assets/838c12c3-dd24-4ee9-ae67-cd0af96e4c19)

Type: **chmod +x info.sh** --> **./info.sh** --> **touch Testscript.sh ; ls -la Testscript.sh**

To change the permission of the file: **chmod 744 Testscript.sh ; ls -la Testscript.sh**

Type: **./Testscript.sh** --> **ls -l /etc/passwd /etc/group**

Type: awk -F '[:]'. '{ print "group:" $1, " groupid:" $3 " members:" $4 }' /etc/group

