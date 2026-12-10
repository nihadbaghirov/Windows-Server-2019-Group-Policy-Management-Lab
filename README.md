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
- `Windows-Server-2019-Group-Policy-Management-Lab.md` — full step-by-step lab documentation.
- `images/` — screenshots supplied as evidence for the lab.

## How to use
Open the main Markdown file to review the objectives, GPO configuration paths, validation commands, troubleshooting reference, and screenshots.

> This is a learning lab. Test restrictive policies in a controlled environment before deploying them in production.

**Author:** Nihad Baghirov
