# Desktop App

## ADHOC

### Requirement: Verified desktop panel TLS

The desktop application SHALL NOT accept a legacy `insecure = true` setting. It SHALL connect using a system-trusted certificate or an exact certificate fingerprint.

#### Scenario: Legacy insecure desktop configuration

- **WHEN** `desktop.toml` contains `insecure = true`
- **THEN** the desktop SHALL refuse to start the panel session
- **AND** it SHALL direct the operator to Configure a certificate fingerprint or trusted certificate.
