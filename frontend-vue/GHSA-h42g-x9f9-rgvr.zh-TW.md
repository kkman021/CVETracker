# GHSA-h42g-x9f9-rgvr — Nu Html Checker（vnu-jar／nu.validator）經請求指定 schema 的未驗證遠端執行程式碼（無 CVE）

| 項目 | 內容 |
|---|---|
| 等級 / Severity | P0-if-nu-html-checker-run-as-service |
| CVSS | 9.8（CVSS 3.1，GitHub 公告；AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H） |
| 已證實遭利用 | 是（W3C 稱 2026-12-19／20 經此漏洞遭入侵；據 The Hacker News） |
| CISA KEV | 否（無 CVE） |
| 面向 | frontend-vue（npm vnu-jar；Java／Maven 套件、vnu.war、Docker 映像同樣受影響） |
| 首次記錄 | 2026-12-23T14:18:00+08:00 |
| 團隊狀態 | 待確認（是否把 Nu Html Checker 當網路服務跑、或會傳入不受信任的 schema 網址，待確認） |

> 截至 2026-12-23 尚無 CVE，所以檔名用 GHSA 編號。

## 漏洞摘要

Nu Html Checker 以 web 服務執行時（`nu.validator.servlet.Main`、`vnu.war` 或 Docker 映像），請求參數 `schema` 與 `preset` 可接受任意 schema 網址（含 `data:` 網址）。Schematron schema 會被編譯成 XSLT，交給內附的 Saxon 9.1 執行，而它的 Java 擴充函式讓 XPath 可以呼叫 `Runtime.exec()` 等方法；`unparsed-text()` 也能讀本機檔案。所以一個未驗證的請求就能以服務帳號執行命令、讀取該帳號可讀的任何檔案（GitHub 公告，2026-12-22 發布）。

W3C 就是這樣被入侵：攻擊者在內部約 32 小時，複製了存放帳號密碼雜湊的目錄、讀取員工與理事會信箱；W3C 把會員資料、內部文件、原始碼、設定與伺服器憑證都視為已外洩，並重設了所有帳號密碼。未歸因、無公開利用程式、無 IoC（The Hacker News 2026-12-22，引 W3C 事件報告）。

## 受影響條件

npm `vnu-jar` 與 Maven `nu.validator:validator` 26.12.22 之前，以及 `vnu.jar`、`vnu.war`、Docker 映像，以網路服務執行時。Maven 套件搭配其宣告的 Saxon-HE 會拒絕 Java 呼叫，但仍能讀本機檔案。命令列工具本身不受影響（`--schema` 由執行者自己提供）；在本機或 CI 檢查自己的 HTML 不受影響，除非有服務把不受信任的 schema 網址傳給 CLI 或 `SimpleDocumentValidator`。

## 建議處置

升級到 26.12.22，並重啟服務或重建映像。修補版只使用啟動時預載的 schema、移除 Schematron 支援（CLI 的 `--schema` 不再接受 Schematron）、不再內附 Saxon。升級前：不要對不受信任的使用者開放服務，或由反向代理拒絕 `schema`／`preset` 不是 presets 檔內原值的請求（POST 本文與網址參數都要擋）。曾對外開放者，視為可能已遭入侵：檢查存取記錄中異常的 `schema`／`preset` 值（POST 本文常不會記錄），並輪替服務帳號讀得到的所有憑證。有 W3C 帳號的人，請把在其他地方重複使用的密碼改掉。

2026-12-24 補充（Phoenix Security 2026-12-23，二手，連結待補）：PyPI 套件 html5validator 0.4.2 內含舊版 vnu.jar（20.6.30），不會有修補（PyPI 最新仍是 2022-05 的 0.4.2）；套件掃描工具看不到內含的 jar。只用來檢查自家 HTML 的風險低。目前仍無 CVE、公開 PoC 或其他受害者的回報。

## 是否需重啟／重新部署

需要：升級後重啟服務，或重建並重新部署映像。

## 參考來源

- https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr
- https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html
- https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/（W3C 事件報告，The Hacker News 引用；未直接讀取）
