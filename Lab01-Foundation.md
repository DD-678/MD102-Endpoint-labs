## Entra join: Join a Test User to SEA-DEV1 (VirtualBox Machine)
1) Configure users and groups, and assign license.
- Created a test user in MS 365 admin center. 
- Checked a test user is connected on Intune and Entra admin center.
  <img width="1307" height="262" alt="Screenshot 2026-12-23 182504" src="https://github.com/user-attachments/assets/d93f714c-a418-45aa-a00d-3f15fcfaa2a0" />

- Assigned a product license to a test user. Later, I diagnosed that a test user doesn't have Entra ID P2 license assigned. I went on Microsoft Entra Admin Center > Billing > Trials > Microsoft Entra ID P2. I took free trial and assigned this license to a test user.
  <img width="667" height="557" alt="Screenshot 2026-12-23 182416" src="https://github.com/user-attachments/assets/641b512e-483e-461b-b6ce-46c4b5d2e7f9" />


- Created the Intune-Pilot-Users group and set the MDM user scope
  <img width="1863" height="516" alt="Screenshot 2026-12-24 223341" src="https://github.com/user-attachments/assets/a5c26053-1bbe-4c97-b063-cd94069af2c5" />

   <img width="538" height="643" alt="Screenshot 2026-12-24 223218" src="https://github.com/user-attachments/assets/be9c2175-1b38-4957-af83-0f0d912a4293" />

- Joined a Windows 11 VM to Microsoft Entra ID
   <img width="1863" height="516" alt="Screenshot 2026-12-24 223341" src="https://github.com/user-attachments/assets/09998fd4-5e4e-4fcb-aebc-940249d47bc1" /> 

- Fixed: the pilot group was empty, so I added the test user
  <img width="1612" height="472" alt="Screenshot 2026-12-24 230845" src="https://github.com/user-attachments/assets/573cfa05-e09b-4634-900c-b886fea775b7" />

- The test user was not joined in AzureAD. I disconnected the test user, and using link:"Joined with Microsoft Entra ID", I joined the test user to the device. 
        Checked AzureADjoined through CMD promt using code: "dsregcmd /status". After joining the test user to device, I was able to
 fix the AzureADJoined from No to YES.

   <img width="1016" height="480" alt="Screenshot 2026-12-24 231358" src="https://github.com/user-attachments/assets/6a85f9b3-d539-4adf-9554-bd0f16e2c10d" />
   <img width="1018" height="875" alt="Screenshot 2026-12-24 231214" src="https://github.com/user-attachments/assets/c44aac09-905f-4b6c-8981-51ba7fd63a3c" />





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

  
