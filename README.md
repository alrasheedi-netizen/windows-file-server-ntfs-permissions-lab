# Windows File Server & NTFS Permissions Lab

## Overview

This project demonstrates the implementation of a Windows File Server using Windows Server 2022, Active Directory Security Groups, Share Permissions, and NTFS Permissions.

---

## Lab Environment

| Component         | Configuration         |
| ----------------- | --------------------- |
| Server OS         | Windows Server 2022   |
| Client OS         | Windows 11 Enterprise |
| Domain            | alrashidi.local       |
| Domain Controller | DC01                  |
| Hypervisor        | VMware Workstation    |

---

## Objectives

* Create departmental shared folders
* Configure Share Permissions
* Configure NTFS Permissions
* Implement Role-Based Access Control
* Validate user access

---

## Shared Folders

```text
C:\Shares\IT
C:\Shares\HR
C:\Shares\Finance
```

---

## Security Groups

* GG_IT
* GG_HR
* GG_Finance

---

## Validation Testing

### Authorized Access

* IT users can access the IT share
* IT users can create and modify files

### Unauthorized Access

* IT users cannot access HR shares
* IT users cannot access Finance shares

---

## Skills Demonstrated

* Active Directory
* Windows Server Administration
* File Sharing
* Security Groups
* NTFS Permissions
* Access Control
* User Management
* Troubleshooting

---

# Screenshots

## Active Directory Structure

![Active Directory Structure](01-Active-Directory-Structure.png.png)

## Share Permissions

![Share Permissions](02-Share-Permissions-GG_IT.png.png)

## NTFS Permissions

![NTFS Permissions](03-NTFS-Permissions-GG_IT.png.png)

## Client Access To Shares

![Client Access](04-Client-Access-To-Shares.png.png)

## Authorized Access Success

![Authorized Access](05-Authorized-Access-Success.png.png)

## Unauthorized Access Denied

![Unauthorized Access Denied](06-Unauthorized-Access-Denied.png.png)

---

# Project Outcome

Successfully deployed and tested a Windows File Server integrated with Active Directory security groups and NTFS permissions.
