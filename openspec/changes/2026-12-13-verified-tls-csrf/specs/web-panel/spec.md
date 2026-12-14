# Web Panel

## ADHOC

### Requirement: Verified AD TLS

The panel SHALL NOT accept `ad.insecure_skip_verify` for directory connections. LDAPS SHALL validate the DC certificate chain and hostname. LDAP writes SHALL require LDAPS or verified StartTLS.

#### Scenario: Insecure directory configuration is rejected

- **WHEN** `ad.insecure_skip_verify` is enabled
- **THEN** the directory connection SHALL fail with a certificate-configuration error
- **AND** credentials SHALL NOT be sent.

### Requirement: Cross-origin mutation protection

The panel SHALL reject state-changing API requests whose browser `Origin` is not the panel's own origin or whose `Sec-Fetch-Site` is `cross-site`.

#### Scenario: Same-site sibling origin attempts a mutation

- **WHEN** a browser sends a POST, PUT, PATCH, or DELETE with an `Origin` different from the panel's host
- **THEN** the panel SHALL return HTTP 403
- **AND** the authenticated handler SHALL not run.
