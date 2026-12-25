## Entra join: Connected Test User to SEA-DEV1 (VirtualBox Machine)
1) Configure users and groups, and assign license.
- Created a test user in MS 365 admin center. 
- Assigned a product license to a test user. Checked a test user is connected on Intune and Entra admin center.
- Later, I diagnose that a test user doesn't have Entra ID P2 license assigned. I went on Microsoft Entra Admin Center > Billing > Trails > Microsoft Entra ID P2. I took free trial and assigned this license to a test user. 


- Created the Intune-Pilot-Users group and set the MDM user scope
- Joined a Windows 11 VM to Microsoft Entra ID
- Fixed: the pilot group was empty, so I added the test user
        The test user was not joined in AzureAD. I disconnected the test user, and using link:"Joined with Microsoft Entra ID", I joined the test user to the device. 
        Checked AzureADjoined through CMD promt using code: "dsregcmd /status". After joining the test user to device, I am able fix the AzureADJoined from No to YES. 

  
