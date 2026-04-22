<p align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Post-Install Configuration</h1>
This tutorial outlines the post-install configuration of the open-source help desk ticketing system osTicket.<br />


<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Compute)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used </h2>

- Windows 10</b> (21H2)

<h2>Post-Install Configuration Objectives</h2>

- Item 1-Configure Roles
- Item 2-Configure Departments
- Item 3-Configure Teams
- Item 4-Configure Agents
- Item 5-Configure Users
- Item 6-Configure SLAs
- Item 7-Configure Help Topics

<h2>Configuration Steps</h2>

<p>
<img width="991" height="454" alt="image" src="https://github.com/user-attachments/assets/8b11581c-5e0d-40c8-9973-b137e70b9aad" /> <img width="988" height="522" alt="image" src="https://github.com/user-attachments/assets/485bb406-e11e-4654-b496-a77684ff62ab" />
</p>
<p>
Created new role called "Supreme Admin" within the osTicket admin panel. The role has all available permissions and functions.
</p>
<br />

<p>
<img width="975" height="393" alt="image" src="https://github.com/user-attachments/assets/cee152a7-0c1f-4e6d-a5dc-b15955c4de8a" /> <img width="967" height="451" alt="image" src="https://github.com/user-attachments/assets/37796135-0c1e-4a5d-9921-982ae6359062" />
</p>
<p>
Created new department called "SysAdmins" 
</p>
<br />

<p>
<img width="976" height="371" alt="image" src="https://github.com/user-attachments/assets/950aaecc-b3d5-4adc-b325-b316d1cbf670" /> <img width="963" height="365" alt="image" src="https://github.com/user-attachments/assets/81a7ceed-4e74-48c6-b99b-8311eacdcf1b" />
</p>
<p>
Created new team called "Online Banking"
</p>
<br />

<p>
<img width="989" height="748" alt="image" src="https://github.com/user-attachments/assets/a3a7a92e-302a-4345-a58a-a788e4c3e7bd" />
</p>
<p>
Allowed any user to create tickets by leaving the "Registration Required" box unchecked.
</p>
<br />

<p>
<img width="1027" height="407" alt="image" src="https://github.com/user-attachments/assets/29b29b0f-e618-4255-8791-516989433441" /> <img width="973" height="454" alt="image" src="https://github.com/user-attachments/assets/055c595e-9414-463a-bbf0-ba51a1e43a3d" />
</p>
<p>
Created two new agent roles. Bob Smith under the SysAdmins department and Bobbi Smith under the Support department.
</p>
<br />

<p>
<img width="979" height="378" alt="image" src="https://github.com/user-attachments/assets/ae91235b-b76b-4458-9cf0-d23782ef3723" /> <img width="973" height="434" alt="image" src="https://github.com/user-attachments/assets/a75f976b-fefd-4160-af8b-05d1c218411b" />
</p>
<p>
Created two new user roles, Jack and Jill.
</p>
<br />

<p>
<img width="973" height="359" alt="image" src="https://github.com/user-attachments/assets/0311e8ad-ce1e-43af-9bde-5a594a9b7430" /> <img width="994" height="479" alt="image" src="https://github.com/user-attachments/assets/e99169f6-1c74-41f5-bf94-9487d25bcc17" />
</p>
<p>
Created three new SLAs, Sev-A (Grace Period; 1 Hour, Schedule; 24/7), Sev-B (Grace Period; 4 Hours, Schedule; 24/7), Sev-C (Grace Period; 8 Hours, Schedule; Business Hours)
</p>
<br />

<p>
<img width="981" height="482" alt="image" src="https://github.com/user-attachments/assets/2f480330-4987-4d08-84a9-557e23647639" /> <img width="977" height="717" alt="image" src="https://github.com/user-attachments/assets/d63a7f02-dc0d-4c21-85b6-674fb6d33bb6" />
</p>
<p>
Created five new help topics for users to choose from when submitting tickets. They were "Business Critical Outage", "Personal Computer Issues", "Equipment Request", "Password Reset", and "Other".
</p>
<br />
