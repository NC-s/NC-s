<a href="https://nc-s.github.io/?lang=en"><img width="100%" src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/harbour.svg?v=3" alt="NC-s · Analyst Programmer in Hong Kong. Open the interactive Victoria Harbour skyline."></a>

<h2>
  <a href="https://github.com/NC-s/NC-s/blob/profile/README.zh-Hant.md"><img align="right" src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/lang-zh.svg" width="99" alt="繁體中文"></a>
  <a href="https://nc-s.github.io/?lang=en#about"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/about-dark.svg?v=2" /><img src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/about-light.svg?v=2" width="173" alt="About Me"></picture></a>
</h2>

I’m an **Analyst Programmer** based in Hong Kong, specialising in full-stack development across mobile, web and cloud.

Recent projects include a bilingual app for two brands, automated purchasing approvals and CRM tools. My role spans systems analysis, API and database design, AWS deployment and production support.

<h2><a href="https://nc-s.github.io/?lang=en#projects"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/featured-dark.svg?v=2" /><img src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/featured-light.svg?v=2" width="317" alt="Featured Projects"></picture></a>
</h2>

### [System Observatory](https://nc-s.github.io/system-observatory/?lang=en#guide)

Simulate a database slowdown across six services. Follow a request through the trace waterfall, compare P50, P95 and P99 latency, then replay the incident.

<p><a href="https://nc-s.github.io/system-observatory/?lang=en#guide" target="_blank" rel="noopener noreferrer"><img width="100%" src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/observatory.svg" alt="System Observatory · Map of six simulated services and their response times"></a></p>

[Open dashboard](https://nc-s.github.io/system-observatory/?lang=en) · [Guided diagnosis](https://nc-s.github.io/system-observatory/?lang=en#guide) · [Trace waterfall](https://nc-s.github.io/system-observatory/?lang=en#waterfall) · [Engineering Notes](https://nc-s.github.io/?lang=en#inside-observatory "Why total time can hide the bottleneck")

### [SQL Query Visualiser](https://nc-s.github.io/sql-query-visualiser/?lang=en&scenario=lookup&min=910&section=compare&planA=narrow&planB=covered)

Two SQL Server 2022 queries use index hints to retrieve the same 712 orders. The non-covering index took **717 logical reads** and the covering index took **6**. With no hint, the optimiser chose the covering index.

[Compare plans](https://nc-s.github.io/sql-query-visualiser/?lang=en&scenario=lookup&min=910&section=compare&planA=narrow&planB=covered) · [Engineering notes](https://nc-s.github.io/?lang=en#inside-sql) · [Reproduce the experiment](https://github.com/NC-s/sql-query-visualiser/blob/main/sql/verify-910.sql)

### [Transaction Playground](https://nc-s.github.io/transaction-playground/?lang=en&scenario=compensation&strategy=refund-lost&recovery=crashed&step=5)

A customer pays $40, but the ticket reservation fails. Restart the worker, recover a missing refund and trace what happens when the payment provider loses its reply. The simulation ends with **two requests and one refund**.

[Resume the failed checkout](https://nc-s.github.io/transaction-playground/?lang=en&scenario=compensation&strategy=refund-lost&recovery=crashed&step=5) · [21 PostgreSQL checks](https://github.com/NC-s/NC-s.github.io/blob/main/docs/demos/postgres-17.txt) · [Reconciliation tests](https://github.com/NC-s/transaction-playground/blob/main/tests/postgres.py)

<details>
<summary><strong>More interactive projects</strong></summary>

- [Cloud Architecture Explorer](https://nc-s.github.io/cloud-architecture-explorer/?lang=en&architecture=ha&demand=280&initial=2) · Send 280 requests per second and watch capacity grow as instances warm up. The example uses simulated traffic and costs.
- [Booking Engine](https://nc-s.github.io/booking-engine/?lang=en#conflict) · Switch between guest and staff views. Cancel a reservation and offer the slot to the next guest for 60 seconds. [View the booking logic](https://github.com/NC-s/booking-engine/blob/main/engine.js)
- [Watch the booking walkthrough](https://nc-s.github.io/booking-engine/film.html?lang=en)

</details>

<h2>
  <a href="https://nc-s.github.io/?lang=en#expertise"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/expertise-dark.svg?v=2" /><img src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/expertise-light.svg?v=2" width="351" alt="Technical Expertise"></picture></a>
</h2>

<p><a href="https://nc-s.github.io/?lang=en#expertise"><picture>  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/tools-mobile.svg?v=7" />  <img width="100%" src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/tools.svg?v=7" alt="Backend, mobile, databases and tools · React Native, Expo, TypeScript, Expo Router, Xcode, iOS, Android, React, Vue, Vite, Node.js, FastAPI, PHP, Laravel, CodeIgniter, SQL Server, PostgreSQL, MySQL, MariaDB, AWS EC2, KMS, RDS, Docker, Playwright, Blender, Live2D, VTube Studio, ComfyUI, ControlNet, OpenPose, Figma, Rust, C++, Raspberry Pi, LoRa, Sigfox, AVR, ARM, VS Code, n8n, Python, Codex, Cursor and Claude Code"></picture></a>
</p>

<details>
<summary><strong>Professional work</strong></summary>

- [**Mobile**](https://nc-s.github.io/?lang=en#skill-mobile) · A bilingual app for iOS and Android built with React Native, TypeScript, Expo and Expo Router. Xcode supports the iOS workflow.
- [**Web**](https://nc-s.github.io/?lang=en#skill-web) and [**data**](https://nc-s.github.io/?lang=en#skill-data) · Vue and PHP applications for purchasing, invoicing and inventory, backed by Laravel and CodeIgniter. SQL Server stored procedures enforce business rules, with regression tests covering changes to stock records.
- [**Cloud**](https://nc-s.github.io/?lang=en#skill-cloud) and [**integrations**](https://nc-s.github.io/?lang=en#skill-backend) · Node.js APIs on Amazon EC2, PostgreSQL on Amazon RDS and key management with AWS KMS. Integrations include Google Calendar, Microsoft Graph, XGate SMS, FCM and Expo push notifications.
- [**Testing & QA**](https://nc-s.github.io/?lang=en#skill-testing) · Playwright tests cover browser workflows. Regression tests check business rules, and layout checks cover both iOS and Android.

</details>

<details>
<summary><strong>Development tools</strong></summary>

- [**Development**](https://nc-s.github.io/?lang=en#skill-ai) · Codex, Cursor and Claude Code help me trace unfamiliar code paths, review small changes and draft regression tests. Other tools include VS Code, GitHub, GitLab, Playwright, Jira and Figma.

</details>

<details>
<summary><strong>Personal research</strong></summary>

- [**Characters and voice**](https://nc-s.github.io/?lang=en#skill-model) · A Japanese-speaking assistant combines VOICEVOX running in Docker with a Live2D character in VTube Studio. Other experiments cover rigging in Blender and pose control with ComfyUI, ControlNet and OpenPose.
- [**Hardware and maps**](https://nc-s.github.io/?lang=en#skill-systems) · A location tracker built with a Raspberry Pi, Sigfox and LoRa records coordinates in MySQL and MariaDB and plots live updates on Google Maps.

</details>

<h2><a href="https://nc-s.github.io/?lang=en#lab"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/lab-dark.svg" /><img src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/lab-light.svg" width="208" alt="Harbour Lab"></picture></a>
</h2>

See a mechanical switch come apart in the [3D Model Viewer](https://nc-s.github.io/model-viewer/?lang=en), then explore eight interactive experiments in graphics, motion, sound and interface design.

<p>
  <a href="https://nc-s.github.io/rain.html?lang=en"><img width="24%" src="https://nc-s.github.io/covers/rain.png" alt="Harbour Rain"></a>
  <a href="https://nc-s.github.io/shader.html?lang=en"><img width="24%" src="https://nc-s.github.io/covers/shader.png" alt="Shader Lab"></a>
  <a href="https://nc-s.github.io/pixel.html?lang=en"><img width="24%" src="https://nc-s.github.io/covers/pixel.png" alt="Pixel Studio"></a>
  <a href="https://nc-s.github.io/voice.html?lang=en"><img width="24%" src="https://nc-s.github.io/covers/voice.png" alt="AI Character Lab"></a>
</p>

<p>
  <a href="https://nc-s.github.io/colour.html?lang=en"><img width="24%" src="https://nc-s.github.io/covers/colour.svg" alt="Palette Studio"></a>
  <a href="https://nc-s.github.io/motion.html?lang=en"><img width="24%" src="https://nc-s.github.io/covers/motion.svg" alt="Motion Studies"></a>
  <a href="https://nc-s.github.io/material.html?lang=en"><img width="24%" src="https://nc-s.github.io/covers/material.svg" alt="Design DNA"></a>
  <a href="https://nc-s.github.io/type.html?lang=en"><img width="24%" src="https://nc-s.github.io/covers/type.svg" alt="Dot Foundry"></a>
</p>

<details>
<summary><strong>Explore all eight experiments</strong></summary>

- [Harbour Rain](https://nc-s.github.io/rain.html?lang=en) · Watch the ferry in mist or rain, from night to dawn and blue hour.
- [Shader Lab](https://nc-s.github.io/shader.html?lang=en) · Tune four presets or write a custom GLSL fragment shader.
- [Pixel Studio](https://nc-s.github.io/pixel.html?lang=en) · Draw on layers and export a GIF or a 24-frame sprite sheet.
- [AI Character Lab](https://nc-s.github.io/voice.html?lang=en) · Chat with Miso, try different expressions and tune device speech.
- [Palette Studio](https://nc-s.github.io/colour.html?lang=en) · Extract a palette from a photo and preview colour vision differences.
- [Motion Studies](https://nc-s.github.io/motion.html?lang=en) · Try 36 interactions and export a custom spring curve.
- [Design DNA](https://nc-s.github.io/material.html?lang=en) · Compare six visual styles and export a DESIGN.md.
- [Dot Foundry](https://nc-s.github.io/type.html?lang=en) · Animate dot lettering and export a GIF, SVG or transparent PNG.

</details>
