# Security Review

**Review date:** 2026-12-13

**Scope:** Full Go and Vue project, with dependency, NTLM, LDAP, SMB, HTTP API, and recent-public-advisory checks.

## Executive Summary

No vulnerability is confirmed in project code or in symbols called by project code.

The original dependency scan found seven published Go module advisories. The project reached zero of these vulnerable symbols/packages, so they were module-level findings rather than confirmed exploitable findings in this application.

The affected Go modules were upgraded on 2026-12-13. A follow-up `govulncheck` reports **no vulnerabilities**.

The frontend production dependency audit found zero vulnerabilities:

- Critical: 0
- High: 0
- Moderate: 0
- Low: 0
- Informational: 0

## Security Finding Summary

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟡 MEDIUM | go.mod | 24 | GO-2026-7052: untrusted input may cause excessive CPU usage in ReverseProxy trailer forwarding | 9/10 |
| 2 | 🟡 MEDIUM | go.mod | 24 | GO-2026-7051: excessive CPU consumption in IDNA processing | 9/10 |
| 3 | 🟡 MEDIUM | go.mod | 24 | GO-2026-6866: HTML rendering may reach invalid ancestor namespace transitions | 9/10 |
| 4 | 🟡 MEDIUM | go.mod | 24 | GO-2026-6860: quadratic HTML text-node coalescing complexity | 9/10 |
| 5 | 🟡 MEDIUM | go.mod | 48 | GO-2026-6824: chi route-context mutation in SuppressNotFound middleware | 9/10 |
| 6 | 🟡 MEDIUM | go.mod | 48 | GO-2026-6823: chi ClientIPFromXFF may permit client-IP spoofing | 9/10 |
| 7 | ⚪ LOW | go.mod | 23 | GO-2026-5932: golang.org/x/crypto/openpgp is unmaintained and unsafe by design | 8/10 |

## Dependency Findings

### Go module advisory details

1. `golang.org/x/net@v0.60.0`
   - GO-2026-7052, fixed in `v0.64.0`
   - GO-2026-7051, fixed in `v0.64.0`
   - GO-2026-6866, fixed in `v0.62.0`
   - GO-2026-6860, fixed in `v0.62.0`

2. `github.com/go-chi/chi/v5@v5.3.1`
   - GO-2026-6824, fixed in `v5.5.0`
   - GO-2026-6823, fixed in `v5.4.0`

3. `golang.org/x/crypto@v0.57.0`
   - GO-2026-5932, fixed in `v0.58.1-0.20261009181718-2f1f834330b2`
   - `govulncheck` does not show this package in project-called vulnerable symbols.

The Go scanner explicitly reported:

- 0 vulnerabilities in project-called symbols.
- 0 vulnerabilities in imported packages.
- 7 vulnerabilities in required modules.

Recommendation: update the three affected modules when a compatible dependency set is verified. This is dependency maintenance, not a confirmed application exploit.

## NTLM Assessment

NTLM support is intentional for legacy Windows 2008 R2 environments and for SMB syncs with standalone or foreign-domain file servers.

Relevant protections found:

- Plain LDAP NTLM use is read-only for AD writes in [internal/ad/conn.go](internal/ad/conn.go): write operations return `ErrNeedsTLS` when the connection is not TLS-protected.
- NTLM password files must be absolute paths, regular files, owned by root, and mode `0600` in [internal/agent/sync.go](internal/agent/sync.go).
- NTLM passwords in the panel are removed from JSON/audit payloads and stored through the panel's sealed-secret mechanism in [internal/server/syncs.go](internal/server/syncs.go).
- Kerberos is the preferred mechanism for SMB/RPC operations.
- NTLMv1 is explicitly rejected on the Samba side and NTLMv2 is required by the documented lab setup.

No exploitable NTLM flaw was confirmed in this repository. NTLM remains a protocol/security risk compared with Kerberos and should be limited to legacy compatibility scenarios over controlled networks. NTLM credentials must not be migrated into production or written into versioned files.

## Recent NemesIIS Check

CVE-2026-142748, publicly referred to as “NemesIIS,” was published in December 2026 and added to CISA's Known Exploited Vulnerabilities catalog.

- CISA: [Critical Vulnerabilities Impacting ASP.NET and .NET Framework Require Immediate Patching](https://www.cisa.gov/news-events/alerts/2026/12/10/critical-vulnerabilities-impacting-aspnet-and-net-framework-require-immediate-patching)
- CISA describes CVE-2026-142748 as unauthenticated remote code execution in affected Microsoft IIS/.NET Framework deployments.
- A second vulnerability, CVE-2026-105519, also affects IIS path-equivalence handling and is KEV-listed.

No IIS, ASP.NET, or Microsoft .NET Framework runtime is part of this project's application stack. The project uses Go, Echo, Vue, Samba, Active Directory, and an embedded SPA.

Conclusion: NemesIIS is relevant as an infrastructure warning for any Windows/IIS host used around this project, but no evidence links it to this repository or its dependencies.

## Tools and Results

- Security-review agent: no confirmed vulnerabilities in project code.
- `govulncheck -show verbose ./...`: 7 module advisories, 0 vulnerable project-called symbols.
- `npm audit --omit=dev --json`: 0 vulnerable production dependencies.
- Repository text search: NTLM and NemesIIS/Nemesis references checked.

## Remediation Priority

1. ~~Update `golang.org/x/net` to a compatible fixed version~~ — completed with `v0.64.0`.
2. ~~Update `github.com/go-chi/chi/v5` to `v5.5.0` or newer~~ — completed with `v5.5.0`.
3. ~~Remove or isolate `golang.org/x/crypto/openpgp` use and update `golang.org/x/crypto`~~ — completed with `x/crypto v0.60.0`; no project call to `openpgp` was found.
4. Continue restricting legacy NTLM to read-only/legacy compatibility paths and require LDAPS or StartTLS for writes.
5. Patch and restart internet-facing Microsoft IIS/.NET Framework hosts, rotate ASP.NET machine keys after patching, and monitor IIS/HTTPERR/WAF logs.

## Remediation Verification

- Updated `golang.org/x/net` from `v0.60.0` to `v0.64.0`.
- Updated `golang.org/x/crypto` from `v0.57.0` to `v0.60.0`.
- Updated `github.com/go-chi/chi/v5` from `v5.3.1` to `v5.5.0`.
- Updated transitively compatible `x/sys`, `x/term`, `x/sync`, `x/text`, and `x/tools`.
- `go test ./internal/ad ./internal/server`: passed.
- Follow-up `govulncheck ./...`: no vulnerabilities found.

## Internal Directory Review

This section records findings confirmed by the focused review of `internal/` and `desktop/internal/panel/`.

| # | Severity | File | Lines | Vulnerability | Confidence |
|---|----------|------|-------|---------------|------------|
| 1 | 🟠 HIGH | internal/ad/conn.go | 96 | LDAPS certificate verification can be disabled by `insecure_skip_verify` | 9/10 |
| 2 | 🟠 HIGH | internal/sambadc/pwmigrate_ldb.go | 347-360 | Password migration accepts NTLM over plaintext LDAP and has an unverified LDAPS fallback | 9/10 |
| 3 | 🟠 HIGH | desktop/internal/panel/panel.go | 66-78 | Legacy desktop configuration accepts any TLS certificate | 9/10 |
| 4 | 🟡 MEDIUM | internal/server/syncs.go | 267-293 | Authenticated Sync browse can be invoked cross-origin without origin or CSRF validation | 8/10 |

## Internal Remediation Status

The confirmed internal findings are remediated in source:

- LDAPS certificate verification is fail-closed for directory connections.
- Password migration no longer uses plaintext LDAP NTLM or unverified LDAPS.
- Legacy desktop `insecure = true` configuration is rejected.
- State-changing API requests now enforce Origin and `Sec-Fetch-Site` cross-origin checks.

### 1. LDAPS certificate verification bypass

`internal/ad/conn.go:96` uses `InsecureSkipVerify` directly from configuration. The setting is intended as a lab-only option, but production configuration can enable it through `config.toml`, environment variables, or the Settings screen.

Impact:

- An active network attacker can present an arbitrary certificate.
- LDAPS credentials and session operations may be exposed to interception.
- CA verification and hostname verification are disabled for that connection.

The setting is not evidence of a default-active vulnerability, because the example configuration explicitly sets it to `false`. It becomes high severity when enabled outside an isolated lab.

Recommended remediation:

- Remove or hard-fail `insecure_skip_verify` outside an explicit lab profile.
- Prefer `ca_file` certificate pinning or trust anchors.
- Add startup logging/alerts for insecure production configuration.

### 2. Password migration plaintext NTLM and unverified LDAPS

`internal/sambadc/pwmigrate_ldb.go:347-360` first attempts NTLM on plaintext LDAP on port 389. It falls back to LDAPS with `InsecureSkipVerify: true` if NTLM fails.

Impact:

- NTLM challenge-response traffic is not protected by a TLS channel.
- On a reachable network path, an attacker can relay or attempt to crack authentication material.
- An LDAPS fallback may connect to an impersonated server.

The password-migration workflow requires privileged source DC access and must not run across untrusted networks.

Recommended remediation:

- Fail closed unless LDAPS or a verified StartTLS connection is available.
- For legacy NTLM compatibility, require LDAP signing/channel binding and document the exact exception.
- Use the source DC's CA certificate and normal hostname verification for every LDAPS connection.

### 3. Legacy desktop accepts any panel certificate

`desktop/internal/panel/panel.go:66-78` supports `insecure = true` from legacy `desktop.toml` files and disables TLS certificate verification.

Impact:

- A network attacker can impersonate the panel.
- Panel sign-in credentials and API traffic can be intercepted or modified.
- The legacy file can remain active if a user upgrades without a certificate pin.

The newer Configure flow prefers a certificate fingerprint. `PinnedTLS` at `panel.go:87-93` performs exact certificate-pin verification and is not affected.

Recommended remediation:

- Reject `insecure = true` for normal desktop startup.
- Offer migration to a fingerprint or system-trusted certificate.
- Require an explicit break-glass action with a visible persistent warning.

### 4. Sync browse lacks origin/CSRF validation

`internal/server/syncs.go:267-293` accepts an authenticated JSON request body but does not validate `Origin`, `Sec-Fetch-Site`, content type, or a CSRF token.

When `auth == "ntlm"`, the handler replaces a caller value with the password kept for the selected sync job and sends it to the agent and source host. Under the preconditions below, this can provide the panel's NTLM credentials to an attacker-controlled SMB endpoint.

Preconditions:

- The operator is logged in with a `Secure` session cookie.
- The attacker controls a same-site sibling origin or otherwise can reach the panel endpoint.
- The sync job ID is known or valid.

Recommended remediation:

- Require `Content-Type: application/json` and validate the JSON media type.
- Reject cross-site and unexpected origins for authenticated mutating requests.
- Bind kept passwords to the saved source host/share, and refuse source substitutions.
- Prefer an application CSRF token or an Origin allowlist.
