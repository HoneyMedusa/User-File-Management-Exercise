# User-File-Management-Exercise
Create new users, manage permissions and install a software package.

## Creating the User "Fairy Princess":
I used the New-LocalUser cmdlet to create a new user named Fairy Princess. A password was assigned, and a description was provided to identify the user. This created a new account on the system.

Command:
New-LocalUser "Fairy Princess" -Password (ConvertTo-SecureString "password123" -AsPlainText -Force) -FullName "Fairy Princess" -Description "User Fairy Princess"

![fairy princess](https://github.com/user-attachments/assets/b4bdd45a-3e93-4c20-8c37-3fb8d55fccb9)


## Adding "Fairy Princess" to the Administrators Group:
To grant Fairy Princess administrative privileges, I added them to the Administrators group using the Add-LocalGroupMember cmdlet. This allows the user to perform system administration tasks.


Command:
Add-LocalGroupMember -Group "Administrators" -Member "Fairy Princess"

![fairy princess admin](https://github.com/user-attachments/assets/30ed73a0-84a9-4991-a9ed-98a11c3e2f7b)


## Installing Google Chrome Using Chocolatey:
I used Chocolatey to install Google Chrome by running the choco install googlechrome -y command, which installs the software automatically without requiring further confirmation.


Command:
choco install googlechrome -y

![install choco](https://github.com/user-attachments/assets/f1ef8423-16da-4315-b240-1f9d7956bcd4)
![7](https://github.com/user-attachments/assets/735eb277-c17a-4f4f-9eac-b975179790d8)



## Summary
I created a new user account named Fairy Princess using PowerShell and set a password.
I added Fairy Princess to the Administrators group to grant administrative rights.
I installed Google Chrome using Chocolatey via PowerShell.
