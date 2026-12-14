# AD Migration

## ADHOC

### Requirement: Verified password-migration LDAP

Password migration SHALL require verified LDAPS and SHALL NOT fall back to plaintext LDAP NTLM.

#### Scenario: Source DC has a valid LDAPS certificate

- **WHEN** the source DC certificate is issued by a trusted CA and matches `dnsHostName`
- **THEN** password migration SHALL authenticate with Kerberos GSSAPI over LDAPS.

#### Scenario: Source DC LDAP is plaintext-only

- **WHEN** LDAPS is unavailable or the certificate cannot be verified
- **THEN** password migration SHALL fail closed
- **AND** credentials SHALL not be sent over plaintext LDAP.
