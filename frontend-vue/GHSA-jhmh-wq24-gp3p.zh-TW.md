# GHSA-jhmh-wq24-gp3p — Vercel eve（npm）偽造工作流程訊息可未驗證遠端執行程式碼（尚無 CVE）

| 項目 | 內容 |
|---|---|
| 等級 / Severity | P0-if-eve-self-hosted |
| CVSS | 9.3（CVSS 4.0，Aikido 引公告；AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H/SC:N/SI:N/SA:N） |
| 已證實遭利用 | 否（Aikido 在自家測試重現 RCE；未見野外利用回報） |
| CISA KEV | 否 |
| 面向 | frontend-vue |
| 首次記錄 | 2026-12-24T22:18:00+08:00 |
| 首次發布 | 2026-12-18（GitHub 公告頁所示發布日期） |
| 團隊狀態 | 待確認（是否有專案以 `eve start` 自架 eve 代理框架待確認） |

## 漏洞摘要

在自架的 eve（Vercel 的 AI 代理框架）中，能連到工作流程端點的未驗證攻擊者可偽造內部工作流程訊息來啟動工作流程；Aikido 的重現中可在主行程執行程式碼，但還需伺服器磁碟上已有攻擊者控制的程式檔。尚未分配 CVE。Aikido 於 2026-12-22 發布；修補版 2026-10-23 已發布。先前巡查漏列，2026-12-24 補列。

## 受影響條件

npm eve 0.7.0～0.82.0，以 `eve start` 自架並使用內建本機 Workflow world，且攻擊者連得到 `/.well-known/workflow/v1/flow`（網際網路或內網，直接或經代理）。不受影響：0.83.0 以上、本機 `eve dev`、部署在 Vercel 上；公告未涵蓋其他 Workflow 後端。

## 建議處置

升級到 eve 0.83.0 以上（npm 顯示 0.83.0 於 2026-10-23 發布，最新 1.27.0，2026-12-24 查），重建並重啟，保持工作流程佇列驗證開啟。升級前在反向代理擋外部存取 `/.well-known/workflow/`，且不要讓應用程式埠對不受信任網路開放。從外部對端點送空的 POST，應回 401 或 403（回 400 代表仍暴露）。檢查 `.workflow-data` 有無異常執行；有可疑跡象就視為已入侵，更換 eve 行程可存取的所有憑證。

## 是否需重啟／重新部署

需要：升級後重建並重啟 eve 伺服器。

## 參考來源

- https://www.aikido.dev/blog/vercel-eve-rce-vulnerability (Aikido, 2026-12-22)
- https://github.com/vercel/eve/security/advisories/GHSA-jhmh-wq24-gp3p (GitHub advisory; not read for this sync, the page was rate-limited)
- https://www.npmjs.com/package/eve
