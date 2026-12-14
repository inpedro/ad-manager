# Verified TLS and API Origin Protection

## Why

The security review found certificate-verification bypasses in LDAPS and desktop panel connections, plaintext NTLM in password migration, and missing cross-origin protection for state-changing API requests.

## What Changes

- Reject `insecure_skip_verify` for directory LDAPS connections and require `ca_file` or a trusted system certificate chain.
- Require verified LDAPS plus Kerberos GSSAPI for password-migration LDAP listing and reject plaintext NTLM LDAP.
- Reject legacy desktop `insecure = true` configuration and migrate operators to certificate fingerprints or system trust.
- Reject cross-origin state-changing HTTP requests through the panel API.
