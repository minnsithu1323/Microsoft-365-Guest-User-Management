#  Microsoft 365 Guest User Management and User Recovery Lab

This lab demonstrates how **guest users** are created and managed using **Microsoft Entra ID (Azure AD)**, how access is granted to an enterprise application, and how **deleted users can be restored** in Microsoft 365 admin center.

---

##  Step-by-Step Implementation

### Step 1: Create a Guest User
- Logged in to **Microsoft Entra ID (Azure AD)**
- Navigated to **Users → New user → Invite external user**
- Entered the guest user’s **name** and **email address**
- Sent the invitation to the guest user

<img src="https://imgur.com/m4Vyikl.png" height="70%" width="70%"/>

---

### Step 2: Verify Guest User Creation
- Guest user appears in the **Users** list

<img src="https://imgur.com/TwZXBHd.png" height="70%" width="70%"/>

---

### Step 3: Assign Application Access (Zoom)
- Navigated to **Enterprise Applications**
- Selected the **Zoom** application
- Clicked **Assign users and groups**

<img src="https://imgur.com/KeS6MXs.png" height="70%" width="70%"/>

---

### Step 4: Select Guest User
- Selected the guest user from the list
- Assigned the guest user to the Zoom application

<img src="https://imgur.com/uiuZGED.png" height="70%" width="70%"/>

---

### Step 5: Verify Guest User Access
- Guest user appears in the **Users and Groups** for Zoom

<img src="https://imgur.com/dy3VG0l.png" height="70%" width="70%"/>

---

### Step 6: Delete an Existing User
- Navigated to **Users**
- Selected user **Kaung Myat**
- Clicked **Delete user**

<img src="https://imgur.com/hVYcAfB.png" height="70%" width="70%"/>

---

### Step 7: Confirm User Deletion
- Verified user **Kaung Myat** was deleted successfully
- Confirmed the user no longer appears in the active users list

<img src="https://imgur.com/oU1h6T1.png" height="70%" width="70%"/>

---

### Step 8: Restore Deleted User
- Navigated to **Deleted users**
- Selected user **Kaung Myat**
- Clicked **Restore user**
- Chose **Auto-generate password**
- Enabled **Require user to change password at next sign-in**

<img src="https://imgur.com/5LjkXOd.png" height="70%" width="70%"/>

---

### Step 9: Verify User Restoration
- Confirmed user **Kaung Myat** has been restored successfully

<img src="https://imgur.com/LBwkItw.png" height="70%" width="70%"/>

---
