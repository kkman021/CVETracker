# GHSA-3p9h-f68w-m6fx — keyv／cacheable npm 蠕蟲（ChainDrop，Shai-Hulud 變種）：惡意版本竊取憑證並自我擴散（尚無 CVE）

| 項目 | 內容 |
|---|---|
| 等級 / Severity | P0-if-malicious-versions-installed |
| CVSS | 無（惡意套件） |
| 已證實遭利用 | 是：惡意版本確實上架，蠕蟲並接管其他維護者帳號重新發布套件（新加坡 CSA 公告；GitHub 公告經 Corgea 轉載）。非 CVE，所以不在 KEV。 |
| CISA KEV | 否 |
| 面向 | frontend-vue |
| 首次記錄 | 2026-12-25T16:19:00+08:00 |
| 首次發布 | 2026-08-04（GitHub 公告頁所示發布日期） |
| 團隊狀態 | 待確認（是否有專案、CI 或開發機在 2026-08-04 前後裝過下列惡意版本待確認） |

## 漏洞摘要

2026-08-04 keyv 與 cacheable 的維護者帳號遭入侵並發布惡意版本。preinstall 會下載獨立的 Bun 執行環境並執行第二階段程式，竊取雲端、CI、Vault、Kubernetes、npm 與 GitHub 憑證，再用偷到的 npm token 重新發布其他套件；新加坡 CSA 稱超過 1,300 個套件版本受影響。GitHub 公告 GHSA-3p9h-f68w-m6fx（別名 MAL-2026-11524）涵蓋 keyv 6.0.0，其他套件另有各自公告。先前巡查漏列，2026-12-25 補列。

## 受影響條件

新加坡 CSA 列出的惡意版本：keyv 6.0.0、flat-cache 6.1.24、file-entry-cache 11.1.6、cacheable-request 13.0.20、cacheable 2.5.1、@cacheable/memory 2.2.1、cache-manager 7.2.10、@cacheable/node-cache 3.1.2、@cacheable/utils 2.5.1、@cacheable/net 2.1.1、ecto 5.0.1（完整清單見 Socket）。據巡查紀錄（StepSecurity、Wiz、Aikido；本次同步未讀）：當天約 09:35 UTC 起上架，主要 11 個版本約 18:10 UTC 前全數退回；@qlik、@ornikar、@servicetitan、@picsart 等套件也受害；植入 repo 的 .claude/settings.json 與 .vscode/tasks.json 會在開啟資料夾或啟動 Claude Code 時執行，--ignore-scripts 擋不住這條路徑。flat-cache、file-entry-cache 常是間接相依（例如 ESLint），沒有直接相依也要查 lockfile。

## 建議處置

在 lockfile、CI 記錄與 npm 快取中搜尋 2026-08-04 前後的上述版本；現在的 lockfile 乾淨不代表當時沒裝過。若曾在允許安裝腳本的情況下裝過，就把該環境視為已入侵：先隔離並保存證據。據巡查紀錄：撤銷 token 前先移除持久化的 gh-token-monitor，因為撤銷 token 會觸發攻擊者的指令（它 24 小時後會自毀）。之後更換所有可存取的憑證（npm、GitHub、雲端、SSH、Kubernetes、Vault），從乾淨映像重建，並檢查 repo 內是否被植入 .claude/settings.json 或 .vscode/tasks.json。指標：setup.mjs、Math_Symbol.js、math_init.js、npm-cache[.]com（CSA）；User-Agent Bun/1.3.13（據巡查紀錄）。

## 是否需重啟／重新部署

需要：重建受影響的環境與 CI runner，不要原地清除。

## 參考來源

- https://corgea.com/advisories/malware/GHSA-3p9h-f68w-m6fx (mirror of the GitHub malware advisory for keyv 6.0.0; alias MAL-2026-11524)
- https://osv.dev/vulnerability/MAL-2026-11524
- https://www.csa.gov.sg/alerts-and-advisories/advisories/ad-2026-009/ (Singapore CSA AD-2026-009, 2026-08-06)
- https://www.stepsecurity.io/blog/chaindrop-npm-worm
- https://socket.dev/supply-chain-attacks/keyv-and-cacheable-compromise
- jaredwray/cacheable issue #1692, Wiz, Aikido, Cycode, SANS ISC diary 33218 (per the scan routine; links to be added)
