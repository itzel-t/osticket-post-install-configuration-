<p>
<align="center">
<img src="https://i.imgur.com/Clzj7Xs.png" height="75%" width="100%"alt="osTicket logo"/>
</p>
<h1>osTicket - Post-Install Configuration</h1>
The purpose of this tutorial is to explain how to configure the open-source ticketing system osTicket after it has been installed. •ᴗ•
<br />


<h2>Environments and Technologies Used</h2>

- Microsoft Azure (Virtual Machines/Computer)
- Remote Desktop
- Internet Information Services (IIS)

<h2>Operating Systems Used</h2>

- Windows 10</b> (21H2)

<h2>Post-Install Configuration Objectives</h2>

- Configure Roles
- Configure Departments
- Configure Teams
- Configure Agents
- Configure Users
- Configure SLA
- Configure Help Topics

<h2>Configuration Steps</h2>

<h3 align="center">Configure Roles</h3>
<br />
<p>
  Admin Panel → Agents → Roles → Add new role
</p>
<p>
  Type "Supreme Admin" in the name of the Definition
</p>
<p>
  <img width="981" height="638" alt="Screen Shot 2025-09-30 at 1 09 49 PM" src="https://github.com/user-attachments/assets/e5b3a3f2-417f-435e-a037-c284df3509f9" />
</p>
<h3 align="center">Permissions → Tickets → Everything is checked off ↓</h3>
<p> 
  <img width="966" height="767" alt="Screen Shot 2025-09-30 at 1 10 41 PM" src="https://github.com/user-attachments/assets/c4ef768e-45e2-4115-a37f-bc11ac41f4b2" />
</p>
 <h3 align="center">In Permission → Task → Everything is checked off ↓</h3> 
 <p> 
   <img width="990" height="620" alt="Screen Shot 2025-09-30 at 1 10 44 PM" src="https://github.com/user-attachments/assets/a2f76d4d-58cd-4d61-8e3d-19a154043860" />
 </p>
  <h3 align="center">In Permission → Knowledgebase → Everything checked off → Add Role ↓</h3>
 <p>
  <img width="1006" height="443" alt="Screen Shot 2025-09-30 at 1 10 47 PM" src="https://github.com/user-attachments/assets/f44ec61c-f53e-49d4-9b35-d7236994440f" />
 </p>
  <h3 align="center">New role added ↓</h3>
 <p>
  <img width="966" height="514" alt="Screen Shot 2025-09-30 at 1 10 54 PM" src="https://github.com/user-attachments/assets/d808ce78-fe53-4011-bf0a-40ecd5611e85" />
</p>
<br />
<br />
<h3 align="center">Configure Departments</h3>
<br />
<p>
  Admin Panel → Agents → Departments.
</p>
<p>
  System Admin.
</p>
<p>
 <img width="963" height="789" alt="Screen Shot 2025-09-30 at 1 13 04 PM" src="https://github.com/user-attachments/assets/d4bbd075-8b25-409a-b167-61fa6fbdda7a" />
</p>
<h3 align="center">New role added ↓ </h3>
<p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 13 57 PM" src="https://github.com/user-attachments/assets/26b537c2-449a-4049-b336-e09821eb3337" />
</p>
<br />
<br />
<h3 align="center">Configure Teams</h3>
<br />
<p>
  Admin Panel → Agents → Teams.
</p>
<p>
  Online Banking:
</p>
<p>
  <img width="970" height="739" alt="Screen Shot 2025-09-30 at 1 15 50 PM" src="https://github.com/user-attachments/assets/fb0fdaf6-8cda-4062-9885-0d370ef8ee09" />

<br />
<br />
<h3 align="center">Allow anyone to create ticket </h3>
<br />
<p>
  Admin Panel → Settings → User Settings.
</p>
<p>
  Make sure "Require registration and login to create tickets" is not selected (ᵕ—ᴗ—)
</p>
<p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 17 02 PM" src="https://github.com/user-attachments/assets/af414b8d-06c8-4749-a8b7-ea2b8b1ca953" />

</p>
<br />
<br />
<h3 align="center">Configure Agents (workers)</h3>
<br />
<p>
  Admin Panel → Agents → Add New.
</p>
<p>
  Jane Doe:
</p>
<p>
  Set a Password to be able to log in and out of the account (ㅅ´ ˘ `)
</p>
<p>
  Username: Jane 
</p>
<p>
  Password: Password1
</p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 20 31 PM" src="https://github.com/user-attachments/assets/94629fc0-7d3c-4f46-bfd4-853acbe5fdec" />
<p>
 <h3 align="center">Select System Admin ↓</h3> 
<p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 25 28 PM" src="https://github.com/user-attachments/assets/6141ceec-9c88-498e-9e16-9b824902bc55" />
</p>  
<h3 align="center">Assign to online banking team ↓</h3> 
<p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 25 44 PM" src="https://github.com/user-attachments/assets/375a9629-6828-44b9-b6c8-4fdf2b1ae1e0" />
</p>
<h3 align="center"> Password Set-up ↓</h3> 
<p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 28 39 PM" src="https://github.com/user-attachments/assets/2ca4d158-b394-4814-8aaa-d5a6d953c9e0" />
</p>
  John Doe:
</p>
<p>
  Set a Password to be able to log in and out of the account (ㅅ´ ˘ `)
</p>
<p>
  Username: John 
</p>
<p>
  Password: Password1
</p> 
<p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 26 52 PM" src="https://github.com/user-attachments/assets/6c0803ed-7003-4990-8639-ca0dd55270ac" />
</p>
<h3 align="center">Place in Support Department ↓</h3> 
<p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 27 16 PM" src="https://github.com/user-attachments/assets/ac0432e1-5d03-4919-b496-cd6f2a83807c" />
</p>
<h3 align="center"> Password Set-up ↓</h3> 
<p> 
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 29 16 PM" src="https://github.com/user-attachments/assets/ecb47c8b-6b8d-4347-b4ed-73c0a66a0068" />
</p>
<h3 align="center">Configure Users (customers)</h3>
<br />
<p>
  Admin Panel → Users → Add New.
</p>
<p>
  Karen User
</p>
<p>
  Remember, the email will be used to open tickets! Don't forget it! (ó﹏ò｡)
</p>
 <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 38 40 PM" src="https://github.com/user-attachments/assets/e9b5cbd0-bf1f-435f-9407-e1a1cb826803" />
<p>
<br />
<br />
<h3 align="center">Configure SLA</h3>
<br />
<p>
  Admin Panel → Manage → SLA.
</p>
<h3 align="center">Sev-A → (1 hour, 24/7) ↓</h3> 
<p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 43 36 PM" src="https://github.com/user-attachments/assets/cfe38eec-4a46-406d-bddf-516e26755413" />
</p> 
<h3 align="center"> Sev-B → (4 hours, 24/7) ↓</h3> 
<p> 
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 44 02 PM" src="https://github.com/user-attachments/assets/25ac77ca-2bc1-45f5-a2b6-2fe7522416e6" />
</p> 
<h3 align="center"> Sev-C → (8 hours, business hours) ↓</h3> 
<p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 44 37 PM" src="https://github.com/user-attachments/assets/8581980f-7de5-470a-ae7b-226e337f2c66" />
</p>
 <h3 align="center"> What it will look like once completed ◝(ᵔᗜᵔ)◜ ↓ </h3>
<p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 44 42 PM" src="https://github.com/user-attachments/assets/e4fc1e68-ccc0-4f8b-a23c-95d89e728953" />
</p>

<br />
<br />
<h3 align="center">Configure Help Topics</h3>
<br />
<p>
  Admin Panel → Manage → Help Topics.
</p>
<h3 align="center">Business Critical Outage ↓</h3> 
<p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 47 10 PM" src="https://github.com/user-attachments/assets/6390fd45-bed7-4fe8-93a2-654f93379e0a" />
</p> 
<h3 align="center">Personal Computer Issues ↓</h3> 
<p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 47 58 PM" src="https://github.com/user-attachments/assets/33fcc605-bba7-44cd-9430-cb7f9a07bc22" />
</p> 
<h3 align="center"> Equipment Request ↓</h3> 
<p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 48 40 PM" src="https://github.com/user-attachments/assets/bba97f51-8d35-4ca8-82d6-facf6d6e53bb" />
</p> 
<h3 align="center"> Password Reset ↓</h3> 
<p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 49 13 PM" src="https://github.com/user-attachments/assets/5fc0374b-62e2-4adc-a27b-c7ea092dbee3" />
</p>
<h3 align="center"> Other ↓</h3> 
<p>
  <img width="1440" height="900" alt="Screen Shot 2025-09-30 at 1 49 38 PM" src="https://github.com/user-attachments/assets/d6779bbe-8e9c-4f61-9810-d21692ff405b" />
</p>
<br />
<br />
<p>
  This now fully configures our osTicket. ( ദ്ദി ˙ᗜ˙ ) I hope this guide clarifies and assists you in setting up your osTicket. It is recommended to practice solving tickets to get accustomed to the website and its functions. ( ◡̀_◡́)ᕤ
</p>
<p>
  This is a crucial skill for any help desk specialist, as they are the primary point of contact between a company and its customers when it comes to resolving issues related to a product or service they offer. ৻(  •̀ ᗜ •́  ৻)
</p>
