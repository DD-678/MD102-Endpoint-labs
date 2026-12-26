## Entra join: Join a Test User to SEA-DEV1 (VirtualBox Machine)
**1) Configure users and groups, and assign license.**
- Created a test user in MS 365 admin center. 
- Checked a test user is connected on Intune and Entra admin center.
  <img width="1307" height="262" alt="Screenshot 2026-12-23 182504" src="https://github.com/user-attachments/assets/d93f714c-a418-45aa-a00d-3f15fcfaa2a0" />

- Assigned a product license to a test user. Later, I diagnosed that a test user doesn't have Entra ID P2 license assigned. I went on Microsoft Entra Admin Center > Billing > Trials > Microsoft Entra ID P2. I took free trial and assigned this license to a test user.
  <img width="667" height="557" alt="Screenshot 2026-12-23 182416" src="https://github.com/user-attachments/assets/641b512e-483e-461b-b6ce-46c4b5d2e7f9" />

- Created the Intune-Pilot-Users group and set the MDM user scope in Microsoft Entra admin center.
  <img width="1863" height="516" alt="Screenshot 2026-12-24 223341" src="https://github.com/user-attachments/assets/a5c26053-1bbe-4c97-b063-cd94069af2c5" />

   <img width="538" height="643" alt="Screenshot 2026-12-24 223218" src="https://github.com/user-attachments/assets/be9c2175-1b38-4957-af83-0f0d912a4293" />

- Joined a Windows 11 VM to Microsoft Entra and Intune.
   <img width="1830" height="433" alt="Screenshot 2026-12-26 004150" src="https://github.com/user-attachments/assets/dd07b7ce-e2f0-46ac-9a68-b1db8382d930" />
   <img width="1847" height="446" alt="Screenshot 2026-12-25 130212" src="https://github.com/user-attachments/assets/e2043637-8ba2-4863-9f3c-4a1e26474873" />

- Fixed: the pilot group was empty, so I added the test user as a member 
  <img width="1612" height="472" alt="Screenshot 2026-12-24 230845" src="https://github.com/user-attachments/assets/573cfa05-e09b-4634-900c-b886fea775b7" />

- The test user was not joined in AzureAD. I disconnected the test user, and using link:"Joined with Microsoft Entra ID", I joined the test user to the device. 
        Checked AzureADjoined through CMD promt using code: "dsregcmd /status". After joining the test user to device, I was able to fix the AzureADJoined from No     to YES.

   <img width="1018" height="875" alt="Screenshot 2026-12-24 231214" src="https://github.com/user-attachments/assets/c44aac09-905f-4b6c-8981-51ba7fd63a3c" />
   <img width="1016" height="480" alt="Screenshot 2026-12-24 231358" src="https://github.com/user-attachments/assets/6a85f9b3-d539-4adf-9554-bd0f16e2c10d" />
   <img width="1020" height="862" alt="Screenshot 2026-12-25 181718" src="https://github.com/user-attachments/assets/7eac5d2e-72ed-44eb-9c18-fdaae344ad4d" />

### Troubleshooting

**Missing Entra ID P2 license**
- Problem: The test user didn't have an Entra ID P2 license.
- Fix: Started a free trial under Billing > Trials in the Entra admin center and assigned the license.

**Empty pilot group**
- Problem: The pilot group had no members.
- Fix: Added the test user to the group.

**Device not Entra joined**
- Problem: `dsregcmd /status` showed `AzureAdJoined : NO`.
- Fix: Disconnected the account, then selected "Join this device to Microsoft Entra ID" and signed in as the test user.
- Result: `AzureAdJoined : YES`

**2) Configure administrative delegation**
- Created the admin test user, named as: HelpDesk Admin. Assigned the license that includes Intune and Entra ID P2 on Global Administrator account on Microsoft 365 admin center. 
  <img width="1837" height="582" alt="Screenshot 2026-12-25 170115" src="https://github.com/user-attachments/assets/be5550f9-0e16-46d9-ab12-ac4e3617b6a3" />
  
- Created an admin group: "Intune-HelpDesk-Admins" and assigned the member on Microsoft Entra admin center.
  <img width="1561" height="542" alt="Screenshot 2026-12-25 141247" src="https://github.com/user-attachments/assets/8abfdd45-707f-4abf-98c3-ad354f0ada51" />

  
- Assigned the Intune role to the admin groups and scope groups on Microsoft Intune admin center. 
  <img width="1198" height="872" alt="Screenshot 2026-12-25 141401" src="https://github.com/user-attachments/assets/f008eb4f-2215-4bba-9a04-a0fbc9c5a91f" />

  
- To test the delegation, I used intune.microsoft.com to signed in with helpdesk.admin@....onmicrosoft.com account on InPrivate window.
- I was able to log in on Intune admin center. However, the helpdesk.admin user was blocked/unauthorized to create an Intune role, which shows the operation is successfully completed. 
  <img width="1856" height="451" alt="Screenshot 2026-12-25 141743" src="https://github.com/user-attachments/assets/0d0cefc5-4fb9-4ef4-bf77-3f2be65314c3" />
  <img width="1856" height="446" alt="Screenshot 2026-12-25 130533" src="https://github.com/user-attachments/assets/83c09ad6-6d2a-43d9-aad7-4f8dee8a486c" />
  <img width="625" height="496" alt="Screenshot 2026-12-25 140200" src="https://github.com/user-attachments/assets/22589650-7d4f-4ea5-9940-e26b24cfe6b5" />


**3) Configure device registration and settings**
 
- Configured the device settings in Microsoft Entra admin center.
- Added Intune-Pilot-Users on Users may join devices to Microsoft Entra ID
  <img width="1842" height="872" alt="Screenshot 2026-12-25 180850" src="https://github.com/user-attachments/assets/217118a0-6f1a-4d22-82f0-73c290987a7c" />
  <img width="1835" height="862" alt="Screenshot 2026-12-25 180915" src="https://github.com/user-attachments/assets/a4df0114-becb-46c2-97a0-0b89c88247a6" />

**4) Configure Windows enrollment policies**

- Created device platform restriction on Microsoft Intune admin center.
  <img width="1843" height="858" alt="Screenshot 2026-12-25 185853" src="https://github.com/user-attachments/assets/72f1031c-d57f-42dd-8115-03b778cc8550" />

- Than gave device limit restriction
  <img width="1853" height="746" alt="Screenshot 2026-12-25 165428" src="https://github.com/user-attachments/assets/3cea0ba8-ef00-4b7d-8385-94f8b0fb02cd" />

- Configured Enrollment Status Page
  <img width="1856" height="692" alt="Screenshot 2026-12-25 165510" src="https://github.com/user-attachments/assets/092821e1-ad7b-4b12-a982-496bbb9b1b9f" />
  <img width="1827" height="866" alt="Screenshot 2026-12-25 165529" src="https://github.com/user-attachments/assets/5092d196-dc83-4aca-8c15-4b97a4f34a24" />



  



  


  
  






  
