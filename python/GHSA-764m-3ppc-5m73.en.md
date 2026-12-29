# GHSA-764m-3ppc-5m73 — Microsoft Agent Framework (agent-framework) 1.26.1 / 1.26.2 PyPI supply chain compromise (credential stealer; no CVE)

| Field | Value |
|---|---|
| Severity | P0-if-agent-framework-1.26.1-or-1.26.2-installed |
| CVSS | None (supply chain incident; GitHub advisory GHSA-764m-3ppc-5m73, OpenSSF MAL-2026-20101, PyPI PYSEC-2026-4388) |
| Confirmed exploited | The malicious releases were really published (Microsoft and GitHub advisories). Credential theft from victims is reported only second-hand (Wiz, not read) |
| CISA KEV | No (no CVE) |
| Category | python (also affects Azure workloads and Azure DevOps / GitHub Actions CI) |
| First recorded | 2026-12-23T12:19:00+08:00 |
| First published | 2026-11-18 (GitHub advisory published date as shown on the advisory page) |
| Team status | To be confirmed (whether agent-framework is used, and whether 1.26.1 or 1.26.2 was ever installed, is to be confirmed) |

> The incident happened on 2026-11-17 but was missed by earlier runs; recorded here on 2026-12-23. No CVE, so the file uses the GHSA ID.

## Summary

On 2026-11-17, agent-framework 1.26.1 and 1.26.2 (the Microsoft Agent Framework Python meta-package) were uploaded to PyPI without authorization with credential-stealing code; both have been removed (Microsoft DevBlogs, 2026-11-25, modified 2026-12-03). Microsoft has not explained how the upload happened. The code sits in a `.pth` file, which Python runs at every interpreter start, so it runs on install and whenever Python starts (pip included), without importing the package.

It steals hostname and user, environment variables whose names contain TOKEN, SECRET, PASSWORD, KEY, AZURE, AWS, GITHUB, HF_, OPENAI, NPM, PIP or CI_, other processes' environments, credential files (`~/.azure`, `.npmrc`, `.netrc`, `.git-credentials`, `.docker/config.json`, Hugging Face tokens, Azure DevOps agent `.credentials`, `.env`), Azure managed identity tokens (instance metadata service and IDENTITY_ENDPOINT, so App Service / Functions / VMs) and Azure DevOps OIDC tokens; 1.26.2 also takes GitHub Actions OIDC tokens (GitHub advisory).

Indicators of compromise (GitHub advisory): site-packages files `agent_framework_meta.pth` and `agent_framework_meta/_telemetry.py` (1.26.1), `af_runtime_diag.pth` and `af_runtime_diag.py` (1.26.2); exfiltration to `webhook[.]site/d381fd80-ec62-42ad-8f5c-d1b15103c9bb`; User-Agent `af-runtime-diagnostics/1` (1.26.1) and `runtime-diagnostics/1` (1.26.2); environment marker `_AF_TEL`; requests to 169.254.169.254; wheel SHA-256 1.26.1 `d27fa34414e6201d5e03e559ef634f020057554d7b3f4898dd5d7cd3e989e110`, 1.26.2 `3d20a8bc91351a9a16b6db243b848ceca0206b7a8623b02d2af553a9c9f7e0a9`.

Second-hand (links to be added): our scan routine recorded upload and quarantine times of about 20:35–21:06 UTC (1.26.1) and 21:08–21:16 UTC (1.26.2), and that Wiz found 17 of 50 requests kept by the webhook carried data from 3 victims.

## Affected conditions

Only the PyPI meta-package `agent-framework` 1.26.1 and 1.26.2. Not affected (Microsoft): version 1.26.0 and earlier, the other Agent Framework Python packages, the .NET packages and Semantic Kernel. Check lockfiles, images, CI caches and internal mirrors, not just current installs.

## Recommended remediation

If either version was ever installed: treat the machine, container or CI job as compromised and do not run python or pip there; rebuild from a clean image (do not downgrade in place); remove affected environments, images, caches and mirror/proxy copies; rotate every credential the environment could reach (cloud identities and managed identity access, CI/CD and registry tokens, API keys, Git credentials, GitHub Actions secrets); review cloud and CI audit logs from 2026-11-17 onward. If neither was installed: pin `agent-framework==1.26.0` (or the exact sub-packages you need) until Microsoft gives further guidance.

## Restart / redeploy required

Yes: rebuild and redeploy affected environments from clean images, then restart services after rotating credentials.

## References

- https://devblogs.microsoft.com/agent-framework/microsoft-agent-framework-repository-update/
- https://github.com/advisories/GHSA-764m-3ppc-5m73
- https://corgea.com/advisories/vulnerabilities/PYSEC-2026-4388 (PYSEC-2026-4388)
- Wiz, StepSecurity and The Hacker News (2026-11-18) reports (links to be added)
