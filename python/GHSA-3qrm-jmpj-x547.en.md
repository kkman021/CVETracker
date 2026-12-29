# GHSA-3qrm-jmpj-x547 — pymilvus 3.0.6 PyPI supply chain compromise (credential stealer; no CVE)

| Field | Value |
|---|---|
| Severity | P0-if-pymilvus-3.0.6-installed |
| CVSS | None (supply chain incident; GitHub advisory GHSA-3qrm-jmpj-x547 "Malicious code in pymilvus", OSV MAL-2026-22228, JFrog Xray XRAY-1214168) |
| Confirmed exploited | The malicious release was really published to PyPI. StepSecurity, JFrog and SafeDep all found that the stealer, as shipped, crashes before sending anything; no confirmed credential theft |
| CISA KEV | No |
| Category | python |
| First recorded | 2026-12-22T18:19:00+08:00 |
| First published | 2026-12-22 (GitHub advisory published date as shown on the advisory page) |
| Team status | To be confirmed (whether pymilvus is used, and whether 3.0.6 was ever installed, is to be confirmed) |

## Summary

On 2026-12-22 an attacker used the Milvus automation account `sre-ci-robot` to push an unsigned commit (89eb3cd, no pull request) straight to `master` and create release v3.0.6. The project's own release workflow then published it to PyPI through trusted publishing, so no PyPI token was stolen (StepSecurity). The package runs a credential stealer at import time. It targets environment variables and `/proc/1/environ`, shell startup files and history, `~/.aws`, `~/.azure`, `~/.kube`, `~/.vault-token`, Git and GitLab credentials, and AI tool credentials such as `~/.claude` and `~/.codex`. As shipped it has bugs that stop it before the network call, so it should not have sent anything; StepSecurity and SafeDep warn the bugs are small to fix. pymilvus has about 3.3 million monthly downloads (JFrog, SafeDep). The GitHub issue reporting it is milvus-io/pymilvus #4037 (SafeDep). As of 08:26 UTC, revocation of the `sre-ci-robot` account's tokens, SSH keys and sessions was still an open item (thecybersecguru). A later secondary report (Machine Herald; link to be added) says the maintainers replaced the account's credentials and now require a person to approve releases; the maintainers' own comment has not been read here. Still no evidence of data leaving any host.

## Affected conditions

- pymilvus 3.0.6 on PyPI (wheel and sdist), listed for about 32 minutes on 2026-12-22, roughly 07:24 to 07:56 UTC (SafeDep; StepSecurity says it was removed between 07:50 and 07:59 UTC). A plain `pip install pymilvus` in that window installed it.
- pymilvus 3.1.0rc122 on TestPyPI.
- 3.0.5 is the last known clean release before the incident. A new release, 3.0.7, was published on PyPI on 2026-12-23 04:18 UTC (PyPI metadata checked 2026-12-24); per the Cloud Security Alliance it was built from the unaffected 3.0 branch (second-hand). In Upwind's sandbox 3.0.6 sent no data in 120 runs (also via CSA).
- Removal from PyPI did not remove every copy (thecybersecguru): the TUNA (Tsinghua) and Tencent Cloud PyPI mirrors already listed 3.0.6 by 07:46 UTC, and both 3.0.6 files could still be downloaded from their direct `files.pythonhosted.org` URLs at 08:36 UTC, so lockfiles that pin full URLs could keep installing it.
- It can also arrive indirectly: langchain-milvus and milvus-haystack allow 3.0.6 in their version ranges (thecybersecguru).

## Recommended remediation

- Check the installed version without importing the package: `pip show pymilvus`.
- If 3.0.6 or 3.1.0rc122 is present, uninstall it and either upgrade to 3.0.7 or pin `pymilvus==3.0.5` (or exclude it with `pymilvus!=3.0.6`).
- Remove the bad versions from lockfiles (including any that pin a direct download URL), container images, CI caches and internal or third-party mirrors you install from, then rebuild those environments. If you use langchain-milvus or milvus-haystack, check which pymilvus version was resolved.
- Block 131[.]162[.]125[.]176 and search egress logs from 2026-12-22 07:00 UTC for connections to it on port 8080. Any match means the host should be treated as compromised and every credential reachable from it rotated from a clean machine.
- Even without a match, rotating cloud, Git, Vault, Kubernetes and AI tool credentials on hosts and CI jobs that imported 3.0.6 is the precaution all three sources recommend.
- Pin dependencies with hashes, and consider waiting a minimum age before installing new releases.

Indicators of compromise: `hxxp://131[.]162[.]125[.]176:8080/collect`; marker string "Supply chain injection: pymilvus package"; commit `89eb3cd11a3fa2ce9c0319c8b5fe64204f0e86be`; branch `sre-ci-robot/pymilvus:probe-inject` (closed PR #4035); `pymilvus/__init__.py` SHA-256 `4a15afd2e627763b22d9ccba980d8a48a32ed7169dad4df7148dab0f1e5b8bef`; 3.0.6 wheel SHA-256 `cb09b05151f251c0daa552122b8e9a61922ff305102dc9ffdd46d9973daaed8d`; 3.0.6 sdist SHA-256 `c85afda291f2f942f4d6972b7085cfd04837abcb6c377c01f8c2f8b5096d98ab`.

Re-filed on 2026-12-23 under GHSA-3qrm-jmpj-x547 (published 2026-12-22; affects 3.0.6 only, no patched version listed; use 3.0.5). OSV lists it as MAL-2026-22228 (published 2026-12-22 12:13 UTC). No CVE as of 2026-12-23.

Added 2026-12-27, per the scan routine (official pymilvus notice of 12-24 on milvus.io; not read for this sync): no evidence that data was sent out; CI account credentials were changed and official releases now need a named approver. Anyone who installed from the GitHub master branch between 07:06 and 07:25 UTC on 12-22 is also affected (new). Malicious __init__.py SHA-256: 4a15afd2e627763b22d9ccba980d8a48a32ed7169dad4df7148dab0f1e5b8bef. Clean version: 3.0.7. Rotate credentials in any environment that imported it.

## Restart / redeploy required

Yes: rebuild and redeploy affected environments and container images after removing the bad version.

## References

- https://github.com/advisories/GHSA-3qrm-jmpj-x547
- https://osv.dev/vulnerability/MAL-2026-22228
- https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer
- https://research.jfrog.com/post/pymilvus-pypi-compromise/
- https://safedep.io/blog/pymilvus-pypi-compromise
- GitHub issue milvus-io/pymilvus #4037 (link to be added)
- https://thecybersecguru.com/news/pymilvus-3-0-6-supply-chain-attack/
- Socket and OX Security reports, Machine Herald report, Mend MSC-2026-14722, Cloud Security Alliance note on 3.0.7 (links to be added)
- https://pypi.org/project/pymilvus/3.0.7/
