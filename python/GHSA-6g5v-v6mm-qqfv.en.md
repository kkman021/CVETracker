# GHSA-6g5v-v6mm-qqfv et al. — Five LiteLLM Proxy security advisories of 2026-12-18 (no CVE yet)

| Field | Value |
|---|---|
| Severity | P0-if-litellm-proxy-used |
| CVSS | Up to 9.9 (CVSS 3.1, GHSA-6g5v-v6mm-qqfv); 9.8 (GHSA-pr9m-xfj5-j534), 8.8 (GHSA-w3rf-r5cc-8jcg); two more at 8.2 and 7.5 per secondary reports |
| Confirmed exploited | No (the five new advisories were only demonstrated by researchers in their own environment; OX and Cloud Security Alliance reported no in-the-wild exploitation as of 12-19); older CVE-2026-42208 and 42271 are KEV-listed, see below |
| CISA KEV | No (the five new advisories) |
| Category | python |
| First recorded | 2026-12-22T12:19:00+08:00 |
| First published | 2026-12-18 (GitHub advisory published date as shown on the advisory page) |
| Team status | To be confirmed (whether LiteLLM, especially the Proxy, is used is to be confirmed) |

> This file uses a GHSA ID in place of a CVE: none of the five had a CVE assigned as of 2026-12-22. It will be re-filed under CVE IDs once assigned.

## Summary

BerriAI published five LiteLLM Proxy security advisories on 2026-12-18; three were confirmed by reading the GitHub advisories:

- **GHSA-6g5v-v6mm-qqfv (Critical 9.9):** with a mixed-case form Content-Type, the authentication step treats the body as empty while the handler parses it as JSON, bypassing field restrictions. Any virtual key holder (even one limited to a single model) can make the proxy send requests to an arbitrary address (including internal hosts) and receive the provider API key, and can read environment variables (master key, database URL, cloud credentials); the master key gives full admin control.
- **GHSA-w3rf-r5cc-8jcg (High 8.8):** spend-log writes lack type checks, allowing database query injection so any virtual key holder can become proxy_admin; a proxy_admin can then escape the custom_code guardrail sandbox and run commands in the container. Requires a database with default spend/error logging.
- **GHSA-pr9m-xfj5-j534 (Critical 9.8):** unauthenticated requests can reach the w3rf path, giving proxy_admin without any key.
- Two more, GHSA-9wxp-g93x-vmcv (8.2) and GHSA-p8hg-wgxh-3m7x (7.5), are known only from OX Security and THN; originals not read.

Related older flaws (CVE records): CVE-2026-42208 (CVSS 4.0 9.3, KEV 2026-05-08, affects 1.81.16–<1.83.7) and CVE-2026-42271 (8.7, KEV 2026-06-08, affects 1.74.2–<1.83.7), both fixed in 1.83.7. Lupovis (12-21, evidence level 2): one group used 42208 against internet-facing unpatched gateways to steal credentials; another entered a cluster via React2Shell (CVE-2025-55182) and used the master key from environment variables to obtain provider keys (9 still valid); 42271 attempts were still seen on 12-21. Lupovis does not claim the five new flaws were exploited.

The custom_code guardrail sandbox that w3rf escapes is also the subject of an older flaw, CVE-2026-40217 (KEV 2026-11-18, affects 1.81.8–<1.83.10); see [CVE-2026-40217](CVE-2026-40217.en.md).

Also per StepSecurity: litellm 1.107.0 was backdoored on PyPI/Docker on 2026-10-21 around 11:39–14:20 UTC; anyone who installed it should treat credentials as exposed.

## Affected conditions

When using the Proxy (gateway) of the pip package `litellm`. 6g5v, w3rf: <1.108.33, 1.109.0–<1.112.9, 1.113.0–<1.113.7, 1.114.0. pr9m: <1.108.21, 1.109.0–<1.111.1. Using LiteLLM only as a library without running the Proxy carries less risk (the advisories focus on the Proxy).

## Recommended remediation

Upgrade to 1.108.33, 1.112.9, 1.113.7 or 1.114.1 (1.108.21, 1.111.1 and 1.114.0 are not enough); never set `general_settings.parse_request_body_like_route` to false. Interim mitigations: reject requests whose Content-Type media type is not all lowercase at a reverse proxy or load balancer; set `disable_spend_logs` and `disable_error_logs` to true (loses that logging); do not enable the custom_code guardrail; do not expose the Proxy to the internet. After upgrading, check for unknown proxy_admin users, keys and guardrails; if exposed, rotate the master key, salt key, database password and provider API keys (revoke provider keys at the provider). If 1.107.0 was ever installed: check site-packages for cook.pth, cook.py and sitecustomize.py, rebuild the environment, and do not run pip/python before cleanup (StepSecurity).

## Restart / redeploy required

Yes: redeploy and restart the Proxy after upgrading; restart again after rotating keys so new values load.

## References

- https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv
- https://github.com/BerriAI/litellm/security/advisories/GHSA-pr9m-xfj5-j534
- https://github.com/BerriAI/litellm/security/advisories/GHSA-w3rf-r5cc-8jcg
- https://www.cve.org/CVERecord?id=CVE-2026-42208
- https://www.cve.org/CVERecord?id=CVE-2026-42271
- GHSA-9wxp-g93x-vmcv, GHSA-p8hg-wgxh-3m7x (originals not read; link to be added)
- The Hacker News 2026-12-18, OX Security, Cloud Security Alliance research note, Lupovis 2026-12-21, StepSecurity (links to be added)
