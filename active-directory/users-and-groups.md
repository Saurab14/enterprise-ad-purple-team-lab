# Active Directory Users and Security Groups

## 1. Overview

This document records the implementation of domain user accounts and role-based security groups in the `corp.lab` Active Directory environment.

The objective is to establish a structured identity-management model using departmental organisational units, dedicated test accounts, and Global Security Groups.

## 2. Environment

| Component            | Configuration  |
| -------------------- | -------------- |
| Domain               | corp.lab       |
| NetBIOS              | CORP           |
| Domain Controller    | DC01           |
| Domain Controller IP | 192.168.56.40  |
| User OU root         | Employees      |
| Security Group OU    | SecurityGroups |

## 3. User Accounts

The lab contains the following planned user accounts:

| Username      | Department | Role                        |
| ------------- | ---------- | --------------------------- |
| jsmith        | IT         | IT Support Specialist       |
| amiller       | Finance    | Finance Officer             |
| rjones        | Sales      | Sales Representative        |
| helpdesk01    | IT         | Helpdesk Technician         |
| test.security | IT         | Security Analyst            |
| spray.test01  | IT         | Authentication Test Account |
| spray.test02  | IT         | Authentication Test Account |
| spray.test03  | IT         | Authentication Test Account |

## 4. Security Groups

| Group                     | Scope  | Category | Purpose                           |
| ------------------------- | ------ | -------- | --------------------------------- |
| GG_IT_Support             | Global | Security | IT support personnel              |
| GG_Security_Analysts      | Global | Security | Security analysts                 |
| GG_Finance_Users          | Global | Security | Finance department                |
| GG_Sales_Users            | Global | Security | Sales department                  |
| GG_Authentication_Testers | Global | Security | Controlled authentication testing |

## 5. Group Membership

| User          | Group                     |
| ------------- | ------------------------- |
| jsmith        | GG_IT_Support             |
| helpdesk01    | GG_IT_Support             |
| test.security | GG_Security_Analysts      |
| amiller       | GG_Finance_Users          |
| rjones        | GG_Sales_Users            |
| spray.test01  | GG_Authentication_Testers |
| spray.test02  | GG_Authentication_Testers |
| spray.test03  | GG_Authentication_Testers |

## 6. Account Security

- Dedicated accounts are used for controlled authentication testing.
- Temporary passwords are assigned during account creation.
- Users are required to change their passwords at their next interactive logon.
- Passwords and credentials are not stored in the repository.
- Test accounts are not members of Domain Admins or Enterprise Admins.
- Group-based administration is preferred over individual resource permissions.

## 7. Validation

The following checks are used to validate the implementation:

- Confirm all expected user accounts exist.
- Confirm users are located in their intended departmental OUs.
- Confirm all five security groups exist.
- Confirm group membership matches the intended role assignments.
- Confirm accounts are enabled and require a password change at next logon.
- Confirm test accounts have not been granted domain administrator privileges.

## 8. Evidence

### 8.1 Active Directory OU Hierarchy

The following screenshot demonstrates the organisational unit structure configured in the corp.lab domain.

![Active Directory OU Hierarchy](../evidence/deployment/active-directory-ou-hierarchy.png)

### 8.2 Domain User Accounts

The following evidence demonstrates the eight domain user accounts and their departmental assignments.

![Active Directory User Accounts](../evidence/deployment/active-directory-user-accounts.png)

### 8.3 Security Groups

The following screenshot demonstrates the five Global Security Groups created in the SecurityGroups OU.

![Active Directory Security Groups](../evidence/deployment/active-directory-security-groups.png)

### 8.4 Group Membership

The following evidence demonstrates the role-based group membership configuration.

![Active Directory Group Membership](../evidence/deployment/active-directory-group-membership.png)

### 8.5 User Account Validation

The following screenshot demonstrates account status and password configuration validation.

![Active Directory User Validation](../evidence/deployment/active-directory-user-validation.png)

## 9. Security Considerations

The authentication-testing accounts are restricted to the isolated lab environment. Authentication testing will use controlled, low-volume attempts and will be monitored through Windows Security events and Wazuh.

No real credentials, password dumps, hashes, or sensitive authentication artifacts should be committed to GitHub.

## 10. Implementation Status

Update this section only after the configuration and validation steps have been completed successfully.

- [x] User accounts created
- [x] Security groups created
- [x] Group memberships assigned
- [x] OU placement verified
- [x] Account security properties verified
- [x] Evidence screenshots captured
