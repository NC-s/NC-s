<a href="https://nc-s.github.io/?lang=zh-Hant"><img width="100%" src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/harbour.svg?v=3" alt="NC-s · 香港系統分析程式員。點擊進入維港雨景互動版。"></a>

<h2>
  <a href="https://github.com/NC-s/NC-s"><img align="right" src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/lang-en.svg" width="99" alt="English"></a>
  <a href="https://nc-s.github.io/?lang=zh-Hant#about"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/about-dark.svg?v=2" /><img src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/about-light.svg?v=2" width="173" alt="關於我"></picture></a>
</h2>

我在香港任職**系統分析程式員**，負責設計 API 和資料庫、開發手機應用和網頁系統，並提供上線後支援。

我為兩個品牌開發雙語預約 App。兩個品牌共用一套 API，顧客在任何一方預約，都會計入同一個限額。在採購系統中，我設計了多級審批流程，讓修改後的採購單重新送審，同時保留歷次審批紀錄。

<h2><a href="https://nc-s.github.io/?lang=zh-Hant#projects"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/featured-dark.svg?v=2" /><img src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/featured-light.svg?v=2" width="317" alt="精選工程作品"></picture></a>
</h2>

### [System Observatory](https://nc-s.github.io/system-observatory/?lang=zh-Hant#guide)

登入正常，下單卻變慢了。在六個模擬服務中，沿着 `POST /v1/orders` 追蹤 Gateway、Checkout 和 Postgres。比較各服務扣除下游等待後的耗時，找出延遲源頭。

<p><a href="https://nc-s.github.io/system-observatory/?lang=zh-Hant#guide" target="_blank" rel="noopener noreferrer"><img width="100%" src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/observatory.svg" alt="System Observatory · 六個模擬服務的拓撲和延遲圖"></a></p>

[故障排查導覽](https://nc-s.github.io/system-observatory/?lang=zh-Hant#guide) · [工程筆記](https://nc-s.github.io/?lang=zh-Hant#inside-observatory "怎樣從總耗時找出瓶頸") · [追蹤選取測試](https://github.com/NC-s/NC-s.github.io/blob/main/system-observatory/tests/guide.test.cjs)

### [SQL Query Visualiser](https://nc-s.github.io/sql-query-visualiser/?lang=zh-Hant&scenario=lookup&min=910&section=compare&planA=narrow&planB=covered&control=1)

同樣查出 712 筆訂單，只有非覆蓋索引時，SQL Server 2022 選擇掃描全表，錄得 **90 次邏輯讀取**。加入覆蓋索引後降至 **6 次**。強制使用原本的索引，才會因逐筆回表而讀取 **717 次**。

[比較執行計劃](https://nc-s.github.io/sql-query-visualiser/?lang=zh-Hant&scenario=lookup&min=910&section=compare&planA=narrow&planB=covered&control=1) · [工程筆記](https://nc-s.github.io/?lang=zh-Hant#inside-sql) · [重現實驗](https://github.com/NC-s/sql-query-visualiser/blob/main/sql/verify-910-control.sql)

### [Transaction Playground](https://nc-s.github.io/transaction-playground/?lang=zh-Hant&scenario=compensation&strategy=refund-lost&recovery=crashed&step=5)

顧客付了 40 美元，卻沒有收到門票。訂單狀態未明時，工作程序會等候確認。確認訂單已取消後，即使退款回應遺失，也能用同一個識別碼重試。模擬支付服務商收到**兩次請求，只退款一次**。

[接手故障訂單](https://nc-s.github.io/transaction-playground/?lang=zh-Hant&scenario=compensation&strategy=refund-lost&recovery=crashed&step=5) · [試試取消狀態未明的情境](https://nc-s.github.io/transaction-playground/?lang=zh-Hant&scenario=compensation&strategy=refund-lost&recovery=before-cancel&step=5) · [25 組 PostgreSQL 驗證](https://github.com/NC-s/NC-s.github.io/blob/main/docs/demos/postgres-17.txt) · [對帳測試程式](https://github.com/NC-s/transaction-playground/blob/main/tests/postgres.py)

<details>
<summary><strong>更多互動作品</strong></summary>

- [Cloud Architecture Explorer](https://nc-s.github.io/cloud-architecture-explorer/?lang=zh-Hant&architecture=ha&demand=280&initial=2) · 模擬每秒 280 個請求，觀察執行個體預熱期間的可用容量及成本。
- [Booking Engine](https://nc-s.github.io/booking-engine/?lang=zh-Hant#conflict) · 切換顧客和職員視角，取消預約後為下一位候補顧客保留時段 60 秒。[查看預約邏輯](https://github.com/NC-s/booking-engine/blob/main/engine.js)
- [觀看預約示範影片](https://nc-s.github.io/booking-engine/film.html?lang=zh-Hant)

</details>

<h2>
  <a href="https://nc-s.github.io/?lang=zh-Hant#expertise"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/expertise-dark.svg?v=2" /><img src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/expertise-light.svg?v=2" width="351" alt="技術專長"></picture></a>
</h2>

<p><a href="https://nc-s.github.io/?lang=zh-Hant#expertise"><picture>  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/tools-zh-mobile.svg?v=7" />  <img width="100%" src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/tools-zh.svg?v=7" alt="後端、流動應用、資料庫及開發工具 · React Native, Expo, TypeScript, Expo Router, Xcode, iOS, Android, React, Vue, Vite, Node.js, FastAPI, PHP, Laravel, CodeIgniter, SQL Server, PostgreSQL, MySQL, MariaDB, AWS EC2, KMS, RDS, Docker, Playwright, Blender, Live2D, VTube Studio, ComfyUI, ControlNet, OpenPose, Figma, Rust, C++, Raspberry Pi, LoRa, Sigfox, AVR, ARM, VS Code, n8n, Python, Codex, Cursor and Claude Code"></picture></a>
</p>

<details>
<summary><strong>工作經驗</strong></summary>

- [**流動應用**](https://nc-s.github.io/?lang=zh-Hant#skill-mobile) · 用 React Native、Expo 和 TypeScript 開發 iOS 和 Android 的二維碼報到及改期功能，透過共用的 Node.js API 檢查時段衝突。
- [**網頁**](https://nc-s.github.io/?lang=zh-Hant#skill-web)與[**資料庫**](https://nc-s.github.io/?lang=zh-Hant#skill-data) · 以 Vue、PHP、Laravel 和 CodeIgniter 開發採購、開票及客戶管理功能。為庫存變更編寫 19 個 SQL Server 回歸測試情境，涵蓋移除項目及重試。
- [**雲端**](https://nc-s.github.io/?lang=zh-Hant#skill-cloud)與[**整合**](https://nc-s.github.io/?lang=zh-Hant#skill-backend) · 在用戶驗收測試環境以 EC2 部署預約 API，並使用 RDS for PostgreSQL。預約日程、電郵和推送通知分別整合 Google Calendar、Microsoft Graph 和 FCM。
- [**測試與品質保證**](https://nc-s.github.io/?lang=zh-Hant#skill-testing) · 以 Playwright 測試網頁操作流程，並透過 Google Play 內部測試及 iOS 模擬器驗證手機應用。

</details>

<details>
<summary><strong>開發工具</strong></summary>

- [**開發工具**](https://nc-s.github.io/?lang=zh-Hant#skill-ai) · 用 Codex、Cursor 和 Claude Code 追查程式流程、拆分改動和補回歸測試。日常也用 VS Code、GitHub、GitLab、Playwright、Jira 和 Figma。

</details>

<details>
<summary><strong>個人研究</strong></summary>

- [**角色與語音**](https://nc-s.github.io/?lang=zh-Hant#skill-model) · 在 Docker 運行 VOICEVOX，讓虛擬助理用日語對話，再用 VTube Studio 驅動 Live2D 角色。我也在研究 Blender 骨架綁定，以及 ComfyUI、ControlNet 和 OpenPose 的姿勢控制。
- [**硬件與地圖**](https://nc-s.github.io/?lang=zh-Hant#skill-systems) · 用 Sigfox、LoRa 和 Raspberry Pi 製作定位系統，將座標寫入 MySQL 和 MariaDB，再用 Google Maps 顯示位置變化。

</details>

<h2><a href="https://nc-s.github.io/?lang=zh-Hant#lab"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/lab-dark.svg" /><img src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/lab-light.svg" width="208" alt="互動實驗室"></picture></a>
</h2>

[3D Model Viewer](https://nc-s.github.io/model-viewer/?lang=zh-Hant) 展示機械鍵軸的分解和線框繪圖。下方另有八個圖像、動態、聲音和介面設計實驗。

<p>
  <a href="https://nc-s.github.io/rain.html?lang=zh-Hant"><img width="24%" src="https://nc-s.github.io/covers/rain.png" alt="維港雨景"></a>
  <a href="https://nc-s.github.io/shader.html?lang=zh-Hant"><img width="24%" src="https://nc-s.github.io/covers/shader.png" alt="光影實驗室"></a>
  <a href="https://nc-s.github.io/pixel.html?lang=zh-Hant"><img width="24%" src="https://nc-s.github.io/covers/pixel.png" alt="像素工房"></a>
  <a href="https://nc-s.github.io/voice.html?lang=zh-Hant"><img width="24%" src="https://nc-s.github.io/covers/voice.png" alt="角色語音實驗室"></a>
</p>

<p>
  <a href="https://nc-s.github.io/colour.html?lang=zh-Hant"><img width="24%" src="https://nc-s.github.io/covers/colour.svg" alt="調色工房"></a>
  <a href="https://nc-s.github.io/motion.html?lang=zh-Hant"><img width="24%" src="https://nc-s.github.io/covers/motion.svg" alt="微互動"></a>
  <a href="https://nc-s.github.io/material.html?lang=zh-Hant"><img width="24%" src="https://nc-s.github.io/covers/material.svg" alt="設計基因"></a>
  <a href="https://nc-s.github.io/type.html?lang=zh-Hant"><img width="24%" src="https://nc-s.github.io/covers/type.svg" alt="點陣字工房"></a>
</p>

<details>
<summary><strong>展開八個互動實驗</strong></summary>

- [維港雨景](https://nc-s.github.io/rain.html?lang=zh-Hant) · 看渡輪穿過霧雨，欣賞維港從深夜到晨曦及藍調時刻的變化。
- [光影實驗室](https://nc-s.github.io/shader.html?lang=zh-Hant) · 試用四種預設效果，或自行編寫 GLSL 片段著色器。
- [像素工房](https://nc-s.github.io/pixel.html?lang=zh-Hant) · 分層繪畫，匯出 GIF 或 24 格精靈圖集。
- [角色語音實驗室](https://nc-s.github.io/voice.html?lang=zh-Hant) · 與 Miso 聊天，切換表情和調節裝置語音。
- [調色工房](https://nc-s.github.io/colour.html?lang=zh-Hant) · 從相片擷取配色，模擬不同色覺。
- [微互動](https://nc-s.github.io/motion.html?lang=zh-Hant) · 體驗 36 種互動，匯出自訂的彈簧曲線。
- [設計基因](https://nc-s.github.io/material.html?lang=zh-Hant) · 比較六套設計風格，匯出 DESIGN.md。
- [點陣字工房](https://nc-s.github.io/type.html?lang=zh-Hant) · 製作點陣字動畫，匯出 GIF、SVG 或透明 PNG。

</details>
