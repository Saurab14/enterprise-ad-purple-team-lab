
# Active Directory Users and Security Groups

## Objective

Create realistic domain identities and role-based security groups for controlled Active Directory administration and security assessment.

## Planned User Accounts

| Account | Department / Purpose | Planned OU |
|---|---|---|
| jsmith | IT employee | Employees/IT |
| amiller | Finance employee | Employees/Finance |
| rjones | Sales employee | Employees/Sales |
| helpdesk01 | Helpdesk test identity | Employees/IT |
| test.security | Security testing identity | Employees/IT |
| spray.test01 | Controlled authentication testing | Dedicated test OU or documented location |
| spray.test02 | Controlled authentication testing | Dedicated test OU or documented location |
| spray.test03 | Controlled authentication testing | Dedicated test OU or documented location |

These are proposed lab identities, not confirmation that the accounts have been created.

## Planned Security Groups

| Group | Purpose |
|---|---|
| GG_IT_Support | IT support role |
| GG_Security_Analysts | Security analyst role |
| IT-Admins | Controlled IT administrative role |

Group membership will be assigned according to documented business roles and least-privilege requirements.

## Account Security Requirements

- Use unique, strong passwords.
- Do not store passwords in scripts or GitHub.
- Use separate standard and administrative identities.
- Avoid unnecessary privileged group membership.
- Use dedicated accounts for controlled authentication testing.
- Document account purpose and group membership.
- Disable or remove test identities when no longer required.

## Implementation Status

- [ ] Confirm OU structure.
- [ ] Create standard user accounts.
- [ ] Create security groups.
- [ ] Assign group memberships.
- [ ] Verify user and group locations.
- [ ] Verify effective permissions.
- [ ] Capture sanitised evidence.

## Evidence

Store sanitised screenshots and command output under:

`evidence/deployment/`

No passwords, password hashes or authentication artefacts should be committed.
