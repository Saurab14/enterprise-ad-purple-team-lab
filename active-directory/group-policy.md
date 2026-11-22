
# Group Policy Configuration

## Objective

Use Group Policy to apply consistent security settings to domain users and computers.

## Planned Policy Areas

- Password and account lockout policy review.
- Windows Defender and firewall configuration.
- PowerShell logging.
- Windows advanced audit policy.
- Security event logging.
- Workstation security baseline.
- Administrative access restrictions.

## Design Principles

- Apply policies to the appropriate OU.
- Avoid unnecessary domain-wide policy changes.
- Test policies on a dedicated workstation first.
- Document policy settings and their security purpose.
- Verify the applied policy using Group Policy tools.

## Validation

Planned commands:

```powershell
gpresult /r

gpresult /h C:\Temp\gpresult.html
```

## Implementation Status

- [ ] Review Default Domain Policy.
- [ ] Design workstation baseline.
- [ ] Configure audit-related policies.
- [ ] Test policy application.
- [ ] Document results.
