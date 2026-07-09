# Active-Directory-security-hardening
Small-scale Active Directory security hardening lab with GPO-based hardening, using 1 domain controller and 1 domain-joined clients.

## Overview

This project demonstrates the design and implementation of an Active Directory lab, focused on practical security hardening. The lab includes domain setup, organisational unit (OU) design, security group design, user creation, password and account lockout policies, GPO-based hardening and validation testing.

## Objectives

- Build a small and realistic AD lab
- Apply baseline security hardening through Group Policy
- Separate standard users from administrative accounts
- Configure password and account lockout settings
- Test and verify applied controls on domain-joined clients
- Produce portfolio-ready documentation and screenshots

## Lab Environment

- 1 Domain Controller
- 1–2 Windows client machines
- Active Directory Domain Services (AD DS)
- Group Policy Management
- Windows Firewall / Microsoft Defender
- Event Viewer for validation and testing

## AD Structure

### Organisational Units
- Servers
- Workstations
- Users
- Admins
- Groups

### Security Groups
- GG-Workstation-LocalAdmins
- GG-Helpdesk-PasswordReset
- GG-IT-Admins
- GG-RemoteDesktop-Workstations

## User Accounts

Example user accounts created in the lab:

- alice.user — standard user
- bob.user — standard user
- sam.admin — administrative account

## Security Controls Implemented

- Password policy
- Account lockout policy
- Separate admin and standard user accounts
- GPO-based workstation hardening
- Windows Firewall enabled
- Microsoft Defender enabled
- Auditing and log validation

## Testing

The following checks were used to validate the lab:

- Domain join successful
- Standard user login successful
- Administrative separation enforced
- Account lockout triggered after failed logons
- GPO settings applied successfully
- Security events visible in Event Viewer

## Screenshots

Screenshots and reports will be added to a link to a word document where a more through report has been made.

## Outcome

This project was built as a compact, realistic Active Directory security hardening lab to demonstrate foundational blue team, Windows administration, and policy hardening skills in a portfolio-ready format.
