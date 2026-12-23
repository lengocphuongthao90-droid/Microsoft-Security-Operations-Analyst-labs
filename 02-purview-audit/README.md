# Microsoft Purview Audit

**Goal:** Check that user and admin activity is being recorded.

## What I did
- Connected to Exchange Online with PowerShell
- Install-Module ExchangeOnlineManagement -Scope CurrentUser
- Connect-ExchangeOnline
- Get-AdminAuditLogConfig | FL UnifiedAuditLogIngestionEnabled
- Set-ExecutionPolicy -Scope CurrentUser RemoteSigned
Import-Module ExchangeOnlineManagement
Connect-ExchangeOnline
- Verified UnifiedAuditLogIngestionEnabled = True

## Problem
Audit search returned "Bad Request" in both the portal and PowerShell.

try connect by powershell 
Search-UnifiedAuditLog -StartDate (Get-Date).AddDays(-7) -EndDate (Get-Date) -ResultSize 10 | Format-Table CreationDate, UserIds, Operations

#close lab 
Disconnect-ExchangeOnline
