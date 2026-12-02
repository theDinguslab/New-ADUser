# New-ADUser

PowerShell script for creating Active Directory user accounts.

## Prerequisites

- Windows PowerShell or PowerShell 7
- ActiveDirectory module
- Permission to create users in the target OU
- Network access to a domain controller

## Usage

```powershell
.\New-ADUser.ps1 -Name "Jane Doe" -SamAccountName "jdoe" -OU "OU=Users,DC=contoso,DC=com"
