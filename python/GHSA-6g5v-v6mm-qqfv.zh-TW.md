# GHSA-6g5v-v6mm-qqfv 等 — LiteLLM Proxy 2026-12-18 五筆安全公告（尚無 CVE）

| 項目 | 內容 |
|---|---|
| 等級 / Severity | P0-if-litellm-proxy-used |
| CVSS | 最高 9.9（CVSS 3.1，GHSA-6g5v-v6mm-qqfv）；9.8（GHSA-pr9m-xfj5-j534）、8.8（GHSA-w3rf-r5cc-8jcg）；另兩筆 8.2、7.5 為轉述 |
| 已證實遭利用 | 否（五筆新公告僅研究人員在自有環境示範，截至 OX、Cloud Security Alliance 12-19 未見野外利用）；舊 CVE-2026-42208、42271 已列 KEV，見下文 |
| CISA KEV | 否（五筆新公告） |
| 面向 | python |
| 首次記錄 | 2026-12-22T12:19:00+08:00 |
| 首次發布 | 2026-12-18（GitHub 公告頁所示發布日期） |
| 團隊狀態 | 待確認（是否使用 LiteLLM、尤其 Proxy，待確認） |

> 本檔以 GHSA 編號暫代 CVE：這五筆截至 2026-12-22 尚未分配 CVE。分配後會改以 CVE 編號建檔。

## 漏洞摘要

BerriAI 於 2026-12-18 公布 LiteLLM Proxy 五筆安全公告，其中三筆已讀 GitHub 公告原文確認：

- **GHSA-6g5v-v6mm-qqfv（Critical 9.9）：** Content-Type 若用大小寫混合的表單類型，驗證階段把請求內容當成空的，處理階段卻照 JSON 解析，繞過欄位限制。持有任一虛擬金鑰（即使只限一個模型）的人就能讓 Proxy 把請求送到任意位址（含內網）並取得供應商 API 金鑰，也能讀取環境變數（主金鑰、資料庫網址、雲端憑證），拿到主金鑰即取得完整管理權。
- **GHSA-w3rf-r5cc-8jcg（High 8.8）：** 花費紀錄寫入未檢查型別，可注入資料庫查詢，任一虛擬金鑰持有人可升為 proxy_admin；proxy_admin 再以 custom_code guardrail 逃出沙箱、在容器內執行命令。需有資料庫且花費／錯誤紀錄為預設設定。
- **GHSA-pr9m-xfj5-j534（Critical 9.8）：** 未驗證的請求也能走到 w3rf 的路徑，免金鑰取得 proxy_admin。
- 另兩筆 GHSA-9wxp-g93x-vmcv（8.2）、GHSA-p8hg-wgxh-3m7x（7.5）只有 OX Security、THN 轉述，原文未讀。

相關舊漏洞（CVE 記錄）：CVE-2026-42208（CVSS 4.0 9.3，KEV 2026-05-08，影響 1.81.16–<1.83.7）與 CVE-2026-42271（8.7，KEV 2026-06-08，影響 1.74.2–<1.83.7），皆修於 1.83.7。Lupovis 12-21 報告（證據強度 2）：有一組人以 42208 打對外未修補的閘道取得憑證；另一組經 React2Shell（CVE-2025-55182）進入叢集，用環境變數中的主金鑰取得供應商金鑰（9 把仍有效）；12-21 仍見 42271 的嘗試。Lupovis 未稱五筆新漏洞遭利用。

w3rf 逃出的 custom_code guardrail 沙箱另有一筆較早的漏洞 CVE-2026-40217（KEV 2026-11-18，影響 1.81.8–<1.83.10），見 [CVE-2026-40217](CVE-2026-40217.zh-TW.md)。

另據 StepSecurity：litellm 1.107.0 曾於 2026-10-21 約 11:39–14:20 UTC 在 PyPI／Docker 被植入後門；裝過該版者應視為憑證已外洩。

## 受影響條件

使用 pip 套件 `litellm` 的 Proxy（閘道）功能時。6g5v、w3rf：<1.108.33、1.109.0–<1.112.9、1.113.0–<1.113.7、1.114.0。pr9m：<1.108.21、1.109.0–<1.111.1。只把 LiteLLM 當函式庫呼叫、不跑 Proxy 者，風險較低（公告聚焦 Proxy）。

## 建議處置

升級到 1.108.33、1.112.9、1.113.7 或 1.114.1（1.108.21、1.111.1、1.114.0 都不夠）；`general_settings.parse_request_body_like_route` 不可設為 false。暫時緩解：在前端反向代理或負載平衡器拒絕 Content-Type 媒體類型不是全小寫的請求；`disable_spend_logs` 與 `disable_error_logs` 設 true（會失去這些紀錄）；不啟用 custom_code guardrail；不要對外開放 Proxy。升級後檢查是否有不明的 proxy_admin 使用者、金鑰與 guardrail；曾暴露者輪替主金鑰、salt key、資料庫密碼與供應商 API 金鑰（供應商金鑰要在供應商端撤銷）。裝過 1.107.0 者：檢查 site-packages 下的 cook.pth、cook.py、sitecustomize.py，重建環境，清除前不要執行 pip／python（StepSecurity 建議）。

## 是否需重啟／重新部署

需要：升級套件後重新部署並重啟 Proxy；輪替金鑰後也要重啟以載入新值。

## 參考來源

- https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv
- https://github.com/BerriAI/litellm/security/advisories/GHSA-pr9m-xfj5-j534
- https://github.com/BerriAI/litellm/security/advisories/GHSA-w3rf-r5cc-8jcg
- https://www.cve.org/CVERecord?id=CVE-2026-42208
- https://www.cve.org/CVERecord?id=CVE-2026-42271
- GHSA-9wxp-g93x-vmcv、GHSA-p8hg-wgxh-3m7x（原文未讀；連結待補）
- The Hacker News 2026-12-18、OX Security、Cloud Security Alliance 研究筆記、Lupovis 2026-12-21、StepSecurity（連結待補）
