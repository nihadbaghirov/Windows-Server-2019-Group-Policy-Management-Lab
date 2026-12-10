# Windows Server 2019 — Group Policy Management Lab

**Author:** Nihad Baghirov

A practical Active Directory and Group Policy lab covering four user-focused GPOs linked to the HR Organizational Unit:

- `HideClock` — hide the system clock.
- `NoProperties` — remove Properties from the This PC context menu.
- `DisableUSB` — restrict removable-storage read/write access.
- `RemoveTaskManager` — prevent users from starting Task Manager.

## Lab environment
- Windows Server 2019
- Active Directory domain: `DC.local`
- Group Policy Management Console
- Windows domain-joined client VM
- VMware Workstation

## Repository contents
# Windows Server 2019 — Group Policy Management Lab

> **Author:** Nihad Baghirov  
> **Focus:** Windows Server Administration | Active Directory | Group Policy Management  
> **Environment:** Windows Server 2019, Active Directory Domain Services, Group Policy Management Console, Windows client VM  
> **Domain:** `DC.local`  
> **Lab type:** Practical administration and endpoint restriction

---

## 1. Lab Overview

This lab demonstrates how to create, configure, link, and verify Group Policy Objects (GPOs) in an Active Directory domain. Four user-focused policies are configured and linked to the **HR Organizational Unit (OU)**.

The practical work covers taskbar restrictions, File Explorer context-menu restrictions, removable-storage access controls, and Task Manager restrictions.

## 2. Objectives

- Create and link multiple GPOs to a specific Organizational Unit.
- Configure policy settings through User Configuration and Administrative Templates.
- Restrict selected Windows features for HR users.
- Refresh and verify Group Policy on a domain client.
- Document the configuration and validation evidence.

## 3. Lab Environment

| Component | Configuration |
|---|---|
| Server OS | Windows Server 2019 |
| Domain | `DC.local` |
| Management console | Group Policy Management Console (GPMC) |
| Target OU | `HR` |
| Client | Windows domain-joined virtual machine |
| Policy scope | User Configuration |
| Virtualization | VMware Workstation |

### Prerequisites

- Active Directory Domain Services is installed and the domain is operational.
- The `HR` OU exists and contains a test user account.
- The Windows client is joined to `DC.local`.
- Group Policy Management tools are available on the server.
- The lab is performed with test accounts and virtual machines.

## 4. GPO Summary

| # | GPO name | Purpose | Configuration scope |
|---|---|---|---|
| 1 | `HideClock` | Remove the clock from the notification area | User Configuration |
| 2 | `NoProperties` | Remove Properties from the This PC context menu | User Configuration |
| 3 | `DisableUSB` | Deny read and write access to selected removable storage | User Configuration |
| 4 | `RemoveTaskManager` | Prevent users from starting Task Manager | User Configuration |

All four GPOs are intended to be linked to the `HR` OU.

## 5. Active Directory and GPO Link Overview

The following screenshot records the HR OU and its linked Group Policy Objects.

![HR OU and linked GPO overview](01-hr-ou-gpo-overview.jpg)

## 6. GPO 1 — HideClock

**Objective:** Hide the system clock from the Windows notification area for users in the HR OU.

### Configuration path

```text
User Configuration
  → Administrative Templates
    → Start Menu and Taskbar
      → Remove Clock from the system notification area
```

Set the policy to **Enabled**, then link the GPO to the `HR` OU.

![HideClock policy configuration](02-hideclock-policy-configuration.jpg)

### Validation

After Group Policy refresh and the required user sign-out/sign-in, check whether the clock is hidden from the taskbar. A separate final-state screenshot was not included in the supplied evidence.

## 7. GPO 2 — NoProperties

**Objective:** Remove the Properties option from the This PC context menu for HR users.

### Configuration path

```text
User Configuration
  → Administrative Templates
    → Desktop
      → Remove Properties from the Computer icon context menu
```

Set the policy to **Enabled** and link the GPO to the `HR` OU.

![NoProperties policy location](04-noproperties-policy-path.jpg)

![NoProperties policy enabled](05-noproperties-policy-enabled.jpg)

### Validation evidence

The supplied screenshot shows the This PC context menu. Use it to check the available context-menu options after the policy has been applied.

![This PC context menu](06-this-pc-context-menu.jpg)

## 8. GPO 3 — DisableUSB

**Objective:** Restrict read and write access to removable storage devices for users in the HR OU.

### Configuration path

```text
User Configuration
  → Administrative Templates
    → System
      → Removable Storage Access
```

Configure the following settings as **Enabled**:

| Policy setting | State |
|---|---|
| CD and DVD: Deny read access | Enabled |
| CD and DVD: Deny write access | Enabled |
| Removable Disks: Deny read access | Enabled |
| Removable Disks: Deny write access | Enabled |
| WPD Devices: Deny read access | Enabled |
| WPD Devices: Deny write access | Enabled |

![DisableUSB removable storage policy settings](07-disableusb-removable-storage-policies.jpg)

### Validation evidence

The supplied client screenshot records an access-denied message when opening removable media.

![Removable media access denied](08-removable-media-access-denied.jpg)

> **Operational note:** These settings restrict the specified removable-storage classes. Validate the effective policy on the target client and test each device type required by the organisation.

## 9. GPO 4 — RemoveTaskManager

**Objective:** Prevent HR users from starting Task Manager.

### Configuration path

```text
User Configuration
  → Administrative Templates
    → System
      → Ctrl+Alt+Del Options
        → Remove Task Manager
```

Set the policy to **Enabled** and link the GPO to the `HR` OU.

![Remove Task Manager policy configuration](09-remove-task-manager-policy.jpg)

### Validation

After policy refresh and user sign-in, test Task Manager access using the supported Windows entry points. A separate screenshot of the resulting Ctrl+Alt+Del screen was not included in the supplied evidence.

## 10. Refresh Group Policy

Run the following command on the domain-joined client to request an immediate policy refresh:

```powershell
gpupdate /force
```

A screenshot from the lab records the command in the Run dialog:

![gpupdate force command](03-gpupdate-force-command.jpg)

User Configuration policies may require the user to sign out and sign in again before the changes are visible.

## 11. Verify Applied Policies

Use the following commands on the client.

### Display applied Group Policies

```powershell
gpresult /r
```

### Generate an HTML report

```powershell
gpresult /h C:\gpo-report.html
```

Open `C:\gpo-report.html` and review the applied Group Policy Objects under the relevant user section. Confirm that the expected GPOs are applied to the test HR user.

## 12. Troubleshooting Reference

| Symptom | Checks |
|---|---|
| GPO is not applied | Confirm the GPO is linked to the correct OU and the user account is located in that OU. |
| Policy changes are not visible | Run `gpupdate /force`, then sign out and sign in again. |
| Expected GPO is missing in results | Run `gpresult /r` and inspect the applied and denied GPO sections. |
| Removable storage remains accessible | Confirm the correct policy settings are enabled and test with a supported removable device. |
| Task Manager is still available | Verify the policy state, GPO scope, link status, and effective user policy. |
| GPO editor is unavailable | Check that Group Policy Management tools are installed and the account has appropriate permissions. |

## 13. Security and Administration Notes

- Test restrictive policies with a dedicated test account before applying them to production users.
- Apply GPOs to the smallest appropriate OU or security group scope.
- Document policy purpose, owner, scope, and change history.
- Confirm that business-critical workflows are not disrupted by USB or Task Manager restrictions.
- Use `gpresult` to verify effective policy rather than relying only on the GPMC configuration view.
- Follow the organisation's change-management and exception procedures.

## 14. Lab Validation Checklist

- [ ] Group Policy Management Console opened.
- [ ] `HR` OU identified in Active Directory.
- [ ] `HideClock` GPO configured and linked.
- [ ] `NoProperties` GPO configured and linked.
- [ ] `DisableUSB` GPO configured and linked.
- [ ] Removable-storage read/write restrictions configured.
- [ ] `RemoveTaskManager` GPO configured and linked.
- [ ] `gpupdate /force` executed on the client.
- [ ] `gpresult /r` reviewed for the test user.
- [ ] Each restriction tested on the domain client.
- [ ] Final configuration and test evidence documented.

## 15. Key Learning Outcomes

Through this lab, I practised managing user-based Group Policy settings in an Active Directory domain. I worked with Administrative Templates, linked multiple GPOs to an OU, refreshed policy on a client, and reviewed effective policy using `gpresult`.

The lab also demonstrates the importance of policy scope, validation, and controlled testing when restricting Windows features in an organisation.

## 16. Repository Structure

```text
Windows-Server-2019-Group-Policy-Management-Lab/
│
├── README.md
├── Windows-Server-2019-Group-Policy-Management-Lab.md
└── images/
    ├── 01-hr-ou-gpo-overview.jpg
    ├── 02-hideclock-policy-configuration.jpg
    ├── 03-gpupdate-force-command.jpg
    ├── 04-noproperties-policy-path.jpg
    ├── 05-noproperties-policy-enabled.jpg
    ├── 06-this-pc-context-menu.jpg
    ├── 07-disableusb-removable-storage-policies.jpg
    ├── 08-removable-media-access-denied.jpg
    └── 09-remove-task-manager-policy.jpg
```

---

**Author:** Nihad Baghirov  
**Project:** Windows Server 2019 — Group Policy Management Lab  
**Purpose:** IT Support / Help Desk / Junior System Administrator portfolio

- `Windows-Server-2019-Group-Policy-Management-Lab.md` — full step-by-step lab documentation.
- `images/` — screenshots supplied as evidence for the lab.

## How to use
Open the main Markdown file to review the objectives, GPO configuration paths, validation commands, troubleshooting reference, and screenshots.

> This is a learning lab. Test restrictive policies in a controlled environment before deploying them in production.

**Author:** Nihad Baghirov
