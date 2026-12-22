# Security Monitor Tools

This folder contains the operational PowerShell scripts for monitoring, advanced auditing and safe autofix of the active codebase root `htdocs`.

Operational scope: the legacy folder `htdocs/htdocs` is excluded from audits and must not be used as a baseline.

## Scripts

- `security-alert-monitor.ps1`
- `security-audit-advanced.ps1`
- `security-autofix-safe.ps1`
- `security-web-audit.ps1`
- `install-scheduled-task.ps1`
- `install-web-audit-task.ps1`
- `security-alert-monitor-task.xml`

## Usage

### Advanced audit

```powershell
# Audit standard con report JSON
powershell -ExecutionPolicy Bypass -File tools/security-monitor/security-audit-advanced.ps1

# Audit con exit code non-zero se esistono finding HIGH
powershell -ExecutionPolicy Bypass -File tools/security-monitor/security-audit-advanced.ps1 -FailOnHigh
```

Default report: `config/logs/security_audit_report.json`

Included checks:

- presence of `.htaccess` in the root and in sensitive folders
- hardening of `uploads/.htaccess`
- PHP scan of the active root only, for legacy or risky patterns
- verification of the security bootstrap, headers, session and CSRF on the root pages

### Safe autofix

```powershell
# Dry-run: pianifica solo i fix safe mancanti
powershell -ExecutionPolicy Bypass -File tools/security-monitor/security-autofix-safe.ps1

# Applica solo create safe e non distruttive
powershell -ExecutionPolicy Bypass -File tools/security-monitor/security-autofix-safe.ps1 -Apply
```

Default report: `config/logs/security_autofix_report.json`

Current autofix rules:

- crea `.htaccess` baseline mancanti in `config/`, `tools/`, `sql/`, `inc/`, `uploads/`
- creates a baseline root `.htaccess` only if absent
- does not overwrite existing files
- uses dry-run by default

Recommended workflow:

1. Run `security-audit-advanced.ps1`
2. Se emergono missing baseline compatibili, eseguire `security-autofix-safe.ps1` in dry-run
3. Apply with `-Apply` only the approved safe fixes
4. Re-run `security-audit-advanced.ps1` for confirmation

### Runtime alert monitor

```powershell
# Report-only (default WhatIf)
powershell -ExecutionPolicy Bypass -File tools/security-monitor/security-alert-monitor.ps1

# Report-only with custom thresholds
powershell -ExecutionPolicy Bypass -File tools/security-monitor/security-alert-monitor.ps1 -MinEventsInWindow 10 -WindowSeconds 600

# Enforce firewall blocks (remove WhatIf explicitly)
powershell -ExecutionPolicy Bypass -File tools/security-monitor/security-alert-monitor.ps1 -ApplyFirewallBlock $true
```

### Schedulable web audit (HTTP/TLS/headers/cookies/exposures)

```powershell
# Audit web safe/passive con report JSON + Markdown
powershell -ExecutionPolicy Bypass -File tools/security-monitor/security-web-audit.ps1 -TargetUrl "https://example.com"

# Audit con exit code non-zero se esistono finding HIGH
powershell -ExecutionPolicy Bypass -File tools/security-monitor/security-web-audit.ps1 -TargetUrl "https://example.com" -FailOnHigh

# Audit arricchito con ZAP Automation Framework locale
powershell -ExecutionPolicy Bypass -File tools/security-monitor/security-web-audit.ps1 -TargetUrl "https://example.com" -EnableZAP

# Runner ZAP standalone con scan passiva (porta proxy scelta automaticamente)
powershell -ExecutionPolicy Bypass -File tools/security-monitor/security-zap-audit-automation.ps1 -TargetUrl "https://example.com"

# Runner ZAP con host/porta proxy espliciti
powershell -ExecutionPolicy Bypass -File tools/security-monitor/security-zap-audit-automation.ps1 -TargetUrl "https://example.com" -ZapProxyHost "127.0.0.1" -ZapProxyPort 8091

# Runner ZAP con active scan e retention personalizzata (mantieni ultime 3 run, max 14 giorni)
powershell -ExecutionPolicy Bypass -File tools/security-monitor/security-zap-audit-automation.ps1 -TargetUrl "https://example.com" -EnableActiveScan -KeepLatestRuns 3 -MaxRunAgeDays 14

# Runner ZAP con finding informational inclusi nel report
powershell -ExecutionPolicy Bypass -File tools/security-monitor/security-zap-audit-automation.ps1 -TargetUrl "https://example.com" -IncludeInformational

# Audit arricchito con Nikto (se Nikto e' installato nel server)
powershell -ExecutionPolicy Bypass -File tools/security-monitor/security-web-audit.ps1 -TargetUrl "https://example.com" -EnableNikto
```

Default reports:

- `config/logs/security_web_audit_report.json`
- `config/logs/security_web_audit_report.md`

Included checks:

- presence of security headers on `/`, `/admin`, `/account`
- cookie flags (`HttpOnly`, `Secure`, `SameSite`)
- banner leakage (`Server`, `X-Powered-By`)
- HTTP -> HTTPS redirect
- risky HTTP methods exposed via `Allow`
- exposure of sensitive paths (`/.git/HEAD`, `/.env`, `/server-status`, `/config/`, `/tools/`, etc.)
- TLS certificate expiry
- optional integration with the OWASP ZAP Automation Framework and Nikto if available on the server side

ZAP operational notes:

- `security-zap-audit-automation.ps1` uses the local ZAP Automation Framework, without depending on Docker.
- the runner creates a dedicated run directory under `config/zap-home/security-zap-audit/` with an isolated ZAP home for each execution.
- **dynamic port selection**: if the requested proxy port (`-ZapProxyPort`, default `8091`) is already in use, the runner automatically detects the first free port in the range `+1..+50`. The port actually used is saved in the JSON report.
- **automatic retention**: at the end of each execution, run directories beyond `-KeepLatestRuns` (default 5) and those older than `-MaxRunAgeDays` days (default 7) are deleted. Cleanup happens after the report is produced, so the latest run is always intact.
- by default `HIGH`, `MEDIUM`, `LOW` findings are imported; `INFORMATIONAL` ones stay excluded unless `-IncludeInformational`.
- with `-EnableActiveScan` the runner separates `passive` and `active` scans, limiting the active scan to the critical paths declared in the script.
- the legacy fallback runner (`security-zap-audit.ps1`) uses its own home and port (`config\zap-home\security-zap-audit-legacy`, port `8092`) to avoid conflicts with the primary runner.
- ZAP runtime artifacts (`config/zap-home/**`) are ignored via `.gitignore` (not tracked in the repo).

Firewall operational note: the live server also has Simplewall. If a ZAP/Nikto audit or a check against the local site fails without a clear application error, first check the server's firewall policy and any exceptions for loopback, Apache and the outbound connections required by the scanner.

## Notes

- The app writes `alerts.log` automatically when suspicious events exceed threshold in `security_bootstrap.php`.
- Firewall blocking is optional and disabled by default.
- Recommended: schedule script every 2-5 minutes via Task Scheduler with least privilege required for your policy.
- `security-audit-advanced.ps1` and `security-autofix-safe.ps1` are meant for manual use or local CI at the end of implementation/fix.
- `security-web-audit.ps1` is meant for daily scheduling or post-deploy: it is a low-risk HTTP/TLS audit, also suitable for production if used without aggressive external scanners.
- validazione live confermata su `C:\xampp\htdocs`: runner ZAP standalone (passive) completato correttamente con porta proxy `8092` (fallback automatico da `8091` in uso).
- `security-web-audit.ps1 -EnableZAP`: completed successfully with the automation runner integration.
- `security-audit-advanced.ps1`: `High: 0 | Medium: 0 | Low: 15 | Total: 15`.
- Autofixes are deliberately conservative: no overwrite, no automatic refactors, no destructive changes.

## Windows Task Scheduler (every 2-5 minutes)

```powershell
# Register task every 5 minutes (safe default, report-only)
powershell -ExecutionPolicy Bypass -File tools/security-monitor/install-scheduled-task.ps1 -IntervalMinutes 5

# Register task every 2 minutes
powershell -ExecutionPolicy Bypass -File tools/security-monitor/install-scheduled-task.ps1 -IntervalMinutes 2

# Enable real firewall blocks (not dry-run)
powershell -ExecutionPolicy Bypass -File tools/security-monitor/install-scheduled-task.ps1 -IntervalMinutes 5 -ApplyFirewallBlock $true

# Register daily web audit at 03:17
powershell -ExecutionPolicy Bypass -File tools/security-monitor/install-web-audit-task.ps1 -TargetUrl "https://example.com" -RunAt "03:17"

# Register daily web audit with optional external scanners when available
powershell -ExecutionPolicy Bypass -File tools/security-monitor/install-web-audit-task.ps1 -TargetUrl "https://example.com" -RunAt "03:17" -EnableZAP $true -EnableNikto $true
```

Alternative import via XML:

```powershell
schtasks /Create /TN "ShaiyaSecurityAlertMonitor" /XML "tools\security-monitor\security-alert-monitor-task.xml" /F
```
