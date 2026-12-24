# GHSA-h42g-x9f9-rgvr — Nu Html Checker (vnu-jar / nu.validator) unauthenticated remote code execution through request-supplied schemas (no CVE)

| Field | Value |
|---|---|
| Severity | P0-if-nu-html-checker-run-as-service |
| CVSS | 9.8 (CVSS 3.1, GitHub advisory; AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H) |
| Confirmed exploited | Yes (W3C reports it was breached through this flaw on 2026-12-19/20; per The Hacker News) |
| CISA KEV | No (no CVE) |
| Category | frontend-vue (npm vnu-jar; also the Java/Maven artifact, vnu.war and the Docker image) |
| First recorded | 2026-12-23T14:18:00+08:00 |
| Team status | To be confirmed (whether the Nu Html Checker runs as a network service, or receives untrusted schema URLs, is to be confirmed) |

> No CVE as of 2026-12-23, so the file uses the GHSA ID.

## Summary

When the Nu Html Checker runs as a web service (`nu.validator.servlet.Main`, `vnu.war` or the Docker image), its `schema` and `preset` request parameters accepted arbitrary schema URLs (including `data:` URLs). Schematron schemas were compiled to XSLT and run by the bundled Saxon 9.1, whose Java extension functions let XPath call methods such as `Runtime.exec()`; `unparsed-text()` could also read local files. So one unauthenticated request can run commands as the service user and read any file that user can read (GitHub advisory, published 2026-12-22).

W3C was breached this way: the attacker was inside for about 32 hours, copied the directory holding account password hashes, read staff and board mailboxes, and W3C treats member records, internal documents, source code, configuration and server credentials as exposed; all account passwords were reset. No attribution, no public exploit code and no IoCs were given (The Hacker News, 2026-12-22, citing W3C's incident report).

## Affected conditions

npm `vnu-jar` and Maven `nu.validator:validator` before 26.12.22, plus `vnu.jar`, `vnu.war` and the Docker image, when run as a network service. The Maven artifact with its declared Saxon-HE refuses the Java calls but can still read local files. The command-line tool on its own is not vulnerable (its `--schema` option takes schemas from the person running it); running it locally or in CI to check your own HTML is not affected, unless a service passes untrusted schema URLs to the CLI or `SimpleDocumentValidator`.

## Recommended remediation

Upgrade to 26.12.22 and restart the service or rebuild the image. The fix only uses schemas preloaded at startup, removes Schematron support (the CLI `--schema` option no longer accepts Schematron) and no longer bundles Saxon. Until then, do not expose the service to untrusted clients, or have a reverse proxy reject any request whose `schema` or `preset` is non-empty and not exactly a value from the presets file, in POST bodies as well as query strings. If an instance was reachable, treat it as possibly compromised: check access logs for unexpected `schema` or `preset` values (POST bodies are often not logged) and rotate any credentials the service user could read. Anyone with a W3C account should change passwords they reused elsewhere.

Added 2026-12-24 (Phoenix Security, 2026-12-23, second-hand; link to be added): the PyPI package html5validator 0.4.2 bundles an old vnu.jar (20.6.30) and will not get the fix (PyPI shows 0.4.2, from 2022-05, as the latest release); package scanners do not see the bundled jar. Using it only to check your own HTML is low risk. Still no CVE, public PoC or other victims reported.

## Restart / redeploy required

Yes: restart the service or rebuild and redeploy the image after upgrading.

## References

- https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr
- https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html
- https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/ (W3C incident report, cited by The Hacker News; not read directly)
