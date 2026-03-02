# SYS-265 - AD GPO and Software Deployment (PuTTY MSI)

> **Lab Goal:** In this lab I used Active Directory and Group Policy to deploy software to a domain-joined workstation. I created and organized an OU for deployment, created a file share for an MSI installer, then used a GPO to push PuTTY to a workstation. Finally, I verified the deployment using Event Viewer and PowerShell.

---

## 📋 Table of Contents

- [Lab Environment](#-lab-environment)
- [Part 1: Prepare the OU, user, and workstation](#-part-1-prepare-the-ou-user-and-workstation)
- [Part 2: Active Directory OU Setup (Deliverable 1)](#-part-2-active-directory-ou-setup-deliverable-1)
- [Part 3: Create Software Share and Place MSI](#-part-3-create-software-share-and-place-msi)
- [Part 4: Install Group Policy Management Console (GPMC)](#-part-4-install-group-policy-management-console-gpmc)
- [Part 5: Create and Link GPO for Software Deployment](#-part-5-create-and-link-gpo-for-software-deployment)
- [Part 6: Deploy and Verify on WKS01 (Deliverable 3)](#-part-6-deploy-and-verify-on-wks01-deliverable-3)
- [Included Script: Setup-OU-MoveObjects.ps1](#-included-script-setup-ou-moveobjectsps1)
- [Reflection](#-reflection)

---

## 🌐 Lab Environment

| Host | Role | Notes |
|------|------|-------|
| AD01 | Domain Controller + DNS | Used for AD PowerShell tasks |
| MGMT01 | Management Server | Hosted the `\\MGMT01-WU\Software` share and GPMC |
| WKS01-WU | Domain Workstation | Target system receiving software |

---

## 🔧 Part 1: Prepare the OU, user, and workstation

### Step 1: Create "Test OU" using the GUI (MGMT01)

1. Log into MGMT01 using your domain admin account.
2. Open **Active Directory Users and Computers**.
   * Start Menu → Windows Tools → Active Directory Users and Computers
3. In the left pane, expand your domain: `wu.local`
4. Right click `wu.local` → **New** → **Organizational Unit**
5. Name the OU: `Test OU`
6. Click **OK**

### Screenshot

<img width="204" height="223" alt="image" src="https://github.com/user-attachments/assets/a070b98f-e6da-45d2-9aa8-e8ca8c9f1a1e" />

---

## 📁 Part 2: Active Directory OU Setup (Deliverable 1)

### Task 1: Create OU and move objects (PowerShell on AD01)

I used a remote PowerShell session from MGMT01 into AD01, imported the ActiveDirectory module, created an OU called **Software Deploy**, then moved **WKS01-WU** and the **wu** user into that OU. After that, I deleted the temporary OU used earlier.

### Commands Used
```powershell
Enter-PSSession -ComputerName ad01-wu
Import-Module ActiveDirectory

# Create the OU
New-ADOrganizationalUnit -Name "Software Deploy" -Path "DC=wu,DC=local"
$ou = "OU=Software Deploy,DC=wu,DC=local"

# Move the workstation computer object
Get-ADComputer -Filter 'Name -like "WKS01*"' | Move-ADObject -TargetPath $ou

# Move the user account
Get-ADUser -Identity "wu" | Move-ADObject -TargetPath $ou

# Delete the old Test OU
Set-ADOrganizationalUnit -Identity "OU=Test OU,DC=wu,DC=local" -ProtectedFromAccidentalDeletion $false
Remove-ADOrganizationalUnit -Identity "OU=Test OU,DC=wu,DC=local" -Recursive -Confirm:$false
```

### Screenshot 
<img width="681" height="94" alt="image" src="https://github.com/user-attachments/assets/a573d6a4-4344-487c-b83c-810a38966371" />

<img width="679" height="77" alt="image" src="https://github.com/user-attachments/assets/9d7ec3f7-3fc9-485d-8f83-704e30bc1c75" />

<img width="534" height="299" alt="image" src="https://github.com/user-attachments/assets/22ecc583-625e-4487-8c05-2e1c14a9ac5e" />

---

## 📦 Part 3: Create Software Share and Place MSI

### Task 2: Download PuTTY MSI on MGMT01

I downloaded the PuTTY 64-bit Windows Installer (.msi) on MGMT01 and saved it into a folder called:
```
C:\Software
```

### Task 3: Create the Software share on MGMT01

I created a Windows file share named **Software** so the MSI could be accessed using a UNC path.

**Important path used for GPO:**
```
\\MGMT01-WU\Software\putty-64bit-0.83-installer.msi
```

### Screenshot

<img width="343" height="302" alt="image" src="https://github.com/user-attachments/assets/9d186cf4-b133-4c29-8112-9c48729449e3" />

<img width="421" height="182" alt="image" src="https://github.com/user-attachments/assets/96113e57-1191-436b-a32d-19a898da726d" />

---

## 🛠️ Part 4: Install Group Policy Management Console (GPMC)

### Why this step was needed

Group Policy Management is required to create and edit GPOs. MGMT01 did not have it available at first, so I installed it using Server Manager.

### Click-by-click install steps (MGMT01)

1. Open **Server Manager**
2. Click **Manage** (top-right)
3. Click **Add Roles and Features**
4. **Before you begin** → click **Next**
5. **Installation Type** → select **Role-based or feature-based installation** → **Next**
6. **Server Selection** → choose **MGMT01-wu.wu.local** → **Next**
7. **Server Roles** → no changes → **Next**
8. **Features** → check **Group Policy Management** → **Next**
9. Click **Install**
10. Wait for **Installation succeeded**, then click **Close**

### Screenshot

<img width="540" height="321" alt="image" src="https://github.com/user-attachments/assets/38c9fcac-18e4-44e6-95aa-0f086332bb15" />

<img width="780" height="555" alt="image" src="https://github.com/user-attachments/assets/9d608c79-9ac1-4a46-b1a7-c564fb7de240" />

---

## 🧩 Part 5: Create and Link GPO for Software Deployment

### Task 4: Create the GPO and link it to the OU
On **MGMT01**, I created a new GPO named **Deploy SW** and linked it to the **Software Deploy** OU.

1. Open **Group Policy Management**  
   - Start → type **Group Policy Management** → open it
2. Expand:  
   - Forest: **wu.local** → **Domains** → **wu.local**
3. Click the OU: **Software Deploy**
4. Right click **Software Deploy** → **Create a GPO in this domain, and Link it here**
5. Name it: **Deploy SW**
6. Click **OK**

#### Screenshot

<img width="746" height="287" alt="image" src="https://github.com/user-attachments/assets/c0541f8e-5524-48c0-9222-20b7a184b5ad" />

---

### Task 5: Assign the PuTTY MSI in the GPO
Next, I edited the **Deploy SW** GPO and added PuTTY as an **Assigned** software package using the UNC share path.

1. In **Group Policy Management**, locate the GPO **Deploy SW**
2. Right click **Deploy SW** → **Edit**
3. Go to:  
   - **Computer Configuration**  
   - **Policies**  
   - **Software Settings**  
   - **Software installation**
4. Right click **Software installation** → **New** → **Package**
5. Browse to the MSI using the UNC share:  
   - `\\MGMT01-WU\Software`
6. Select:  
   - `putty-64bit-0.83-installer.msi`
7. Choose: **Assigned**
8. Confirm the package appears under **Software installation**
9. Close the editor

**UNC path used:**

<img width="786" height="292" alt="image" src="https://github.com/user-attachments/assets/954e2e3c-b6d3-4150-b57b-16976d1c741a" />

---

## ✅ Part 6: Deploy and Verify on WKS01 (Deliverable 3)

### Task 6: Apply Group Policy and reboot

On WKS01, I forced the policy update and rebooted to allow the software deployment to apply.
```cmd
gpupdate /force
```

After reboot, PuTTY was available on the workstation.

### Screenshot

<img width="649" height="782" alt="image" src="https://github.com/user-attachments/assets/52f44981-ec14-41fa-9bbd-e24dcc185f72" />

---

### Task 7: Verify using Event Viewer (System Log)

On WKS01, I opened **Event Viewer** and confirmed the software deployment succeeded.

**Event Viewer Path:**
```
Event Viewer → Windows Logs → System
```

**Provider:** Application Management Group Policy

Event showed PuTTY assignment succeeded.

### Screenshot

<img width="764" height="508" alt="image" src="https://github.com/user-attachments/assets/84d731f1-ce75-4c45-985f-5382ee3ec690" />

---

### Task 8: Verify using PowerShell (System Log)

On WKS01, I used PowerShell to query the System log for the PuTTY success event.
```powershell
Get-WinEvent -LogName System | Where-Object { $_.ProviderName -eq "Application Management Group Policy" -and $_.Message -match "PuTTY" -and $_.Message -match "succeeded" } | Select-Object -First 1 TimeCreated, ProviderName, Id, LevelDisplayName, Message | Format-List
```
<img width="685" height="178" alt="image" src="https://github.com/user-attachments/assets/961f2b30-b23d-4986-ac96-956833d444c2" />

---

## 🐍 Included Script: Setup-OU-MoveObjects.ps1

### Setup-OU-MoveObjects.ps1

Before running the script, I created a `.ps1` file.

#### Step 1: Navigate to Documents folder

**On AD01** (or from MGMT01 after connecting with `Enter-PSSession ad01-wu`):
```powershell
cd "$env:USERPROFILE\Documents"
```

#### Step 2: Create the script file
```powershell
New-Item -Path .\Setup-OU-MoveObjects.ps1 -ItemType File -Force
```

#### Step 3: Open the file in Notepad
```powershell
notepad ".\Setup-OU-MoveObjects.ps1"
```

#### Step 4: Paste the full script code into Notepad

#### Step 5: Click File → Save, then close Notepad

---

### Quick test run

#### 1. Allow scripts for this session only:
```powershell
Set-ExecutionPolicy -Scope Process Bypass -Force
```

#### 2. Run the script:
```powershell
.\Setup-OU-MoveObjects.ps1
---

### Full Script Code

This script creates (or reuses) an OU, lets me select users and computers to move, and can optionally delete an old OU. It also shows available objects to help choose correctly.

**Save as:** `Setup-OU-MoveObjects.ps1`
```powershell
<# 
.SYNOPSIS
  Interactive OU setup + move users/computers + optional delete old OU.
.NOTES
  Run as Domain Admin on a Domain Controller (or in Enter-PSSession to AD01).
#>

try {
    Import-Module ActiveDirectory -ErrorAction Stop
} catch {
    Write-Error "ActiveDirectory module not available. Run this on AD01 (DC) or install RSAT AD tools."
    exit 1
}

function Get-DomainDN { (Get-ADDomain).DistinguishedName }

function Ensure-OU {
    param([string]$OUName,[string]$DomainDN)
    $ouDN = "OU=$OUName,$DomainDN"
    $existing = Get-ADOrganizationalUnit -LDAPFilter "(distinguishedName=$ouDN)" -ErrorAction SilentlyContinue
    if ($null -eq $existing) {
        Write-Host "[+] Creating OU: $OUName"
        New-ADOrganizationalUnit -Name $OUName -Path $DomainDN | Out-Null
    } else {
        Write-Host "[i] OU already exists: $OUName"
    }
    return $ouDN
}

function Show-Computers {
    param([string]$FilterText="*")
    Get-ADComputer -Filter "Name -like '$FilterText'" |
        Select Name, DistinguishedName | Sort Name
}

function Show-Users {
    param([string]$FilterText="*")
    Get-ADUser -Filter "Name -like '$FilterText'" |
        Select Name, SamAccountName, DistinguishedName | Sort Name
}

function Move-ComputersToOU {
    param([string[]]$ComputerNames,[string]$TargetOUDN)
    foreach ($c in $ComputerNames) {
        $cTrim = $c.Trim()
        if ([string]::IsNullOrWhiteSpace($cTrim)) { continue }
        $obj = Get-ADComputer -Identity $cTrim -ErrorAction SilentlyContinue
        if ($null -eq $obj) { Write-Warning "[-] Computer not found: $cTrim"; continue }
        Move-ADObject -Identity $obj.DistinguishedName -TargetPath $TargetOUDN
        Write-Host "[+] Moved computer '$($obj.Name)' to $TargetOUDN"
    }
}

function Move-UsersToOU {
    param([string[]]$UserSamAccountNames,[string]$TargetOUDN)
    foreach ($u in $UserSamAccountNames) {
        $uTrim = $u.Trim()
        if ([string]::IsNullOrWhiteSpace($uTrim)) { continue }
        $obj = Get-ADUser -Identity $uTrim -ErrorAction SilentlyContinue
        if ($null -eq $obj) { Write-Warning "[-] User not found (SamAccountName): $uTrim"; continue }
        Move-ADObject -Identity $obj.DistinguishedName -TargetPath $TargetOUDN
        Write-Host "[+] Moved user '$($obj.SamAccountName)' to $TargetOUDN"
    }
}

function Delete-OUIfRequested {
    param([string]$OUName,[string]$DomainDN)
    $ouDN = "OU=$OUName,$DomainDN"
    $existing = Get-ADOrganizationalUnit -LDAPFilter "(distinguishedName=$ouDN)" -ErrorAction SilentlyContinue
    if ($null -eq $existing) { Write-Host "[i] OU not found, nothing to delete: $OUName"; return }

    Write-Host "[!] Deleting OU: $OUName"
    try {
        Set-ADOrganizationalUnit -Identity $ouDN -ProtectedFromAccidentalDeletion $false -ErrorAction Stop
        Write-Host "[+] Removed accidental deletion protection."
    } catch {
        Write-Warning "[!] Could not change ProtectedFromAccidentalDeletion (may already be false)."
    }

    try {
        Remove-ADOrganizationalUnit -Identity $ouDN -Recursive -Confirm:$false -ErrorAction Stop
        Write-Host "[+] Deleted OU '$OUName'."
    } catch {
        Write-Error "Failed to delete OU '$OUName': $($_.Exception.Message)"
    }
}

$domainDN = Get-DomainDN
Write-Host "Domain DN: $domainDN`n"

$targetOUName = Read-Host "Enter the OU name to create/use (example: Software Deploy)"
if ([string]::IsNullOrWhiteSpace($targetOUName)) { Write-Error "OU name cannot be blank."; exit 1 }

$targetOUDN = Ensure-OU -OUName $targetOUName -DomainDN $domainDN
Write-Host ""

$showComps = Read-Host "Show available computers before choosing? (Y/N)"
if ($showComps.Trim().ToUpper() -eq "Y") {
    $compFilter = Read-Host "Computer name filter (example: WKS*). Leave blank for all"
    if ([string]::IsNullOrWhiteSpace($compFilter)) { $compFilter = "*" }
    Show-Computers -FilterText $compFilter | Format-Table -AutoSize
    Write-Host ""
}

$compInput = Read-Host "Enter computer NAME(s) to move (comma-separated). Example: WKS01-WU"
if (-not [string]::IsNullOrWhiteSpace($compInput)) {
    Move-ComputersToOU -ComputerNames ($compInput.Split(",")) -TargetOUDN $targetOUDN
}
Write-Host ""

$showUsers = Read-Host "Show available users before choosing? (Y/N)"
if ($showUsers.Trim().ToUpper() -eq "Y") {
    $userFilter = Read-Host "User display-name filter (example: wu*). Leave blank for all"
    if ([string]::IsNullOrWhiteSpace($userFilter)) { $userFilter = "*" }
    Show-Users -FilterText $userFilter | Format-Table -AutoSize
    Write-Host ""
}

Write-Host "NOTE: Enter user SamAccountName(s) (ex: wu, wu.dong) not the display name."
$userInput = Read-Host "Enter user SamAccountName(s) to move (comma-separated)"
if (-not [string]::IsNullOrWhiteSpace($userInput)) {
    Move-UsersToOU -UserSamAccountNames ($userInput.Split(",")) -TargetOUDN $targetOUDN
}
Write-Host ""

$delOld = Read-Host "Do you want to delete an old OU (example: Test OU)? (Y/N)"
if ($delOld.Trim().ToUpper() -eq "Y") {
    $oldOUName = Read-Host "Enter the OU name to delete (exact OU name)"
    if (-not [string]::IsNullOrWhiteSpace($oldOUName)) {
        Delete-OUIfRequested -OUName $oldOUName -DomainDN $domainDN
    }
}
Write-Host ""

Write-Host "=== Objects currently in OU '$targetOUName' ==="
Get-ADObject -Filter * -SearchBase $targetOUDN |
    Select Name, ObjectClass |
    Sort ObjectClass, Name |
    Format-Table -AutoSize

Write-Host "`n[Done]"
```

<img width="652" height="345" alt="image" src="https://github.com/user-attachments/assets/eb04d0f1-9bdd-412e-bf04-6691183d7ea5" />

<img width="616" height="532" alt="image" src="https://github.com/user-attachments/assets/d082f5d1-7898-437e-8cb5-04f493b7b967" />

---

## 💡 Reflection

This lab showed how Group Policy can automate software deployment in a Windows domain environment. Creating an OU and linking a GPO gives a clean way to target only specific computers and users. The software share made it possible for WKS01 to access the MSI using a UNC path, and using Event Viewer plus PowerShell gave solid verification that the policy applied successfully.

---