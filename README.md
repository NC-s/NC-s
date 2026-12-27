<a href="https://nc-s.github.io/?lang=en"><img width="100%" src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/harbour.svg?v=3" alt="NC-s · Analyst Programmer in Hong Kong. Open the interactive Victoria Harbour skyline."></a>

<h2>
  <a href="https://github.com/NC-s/NC-s/blob/profile/README.zh-Hant.md"><img align="right" src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/lang-zh.svg" width="99" alt="繁體中文"></a>
  <a href="https://nc-s.github.io/?lang=en#about"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/about-dark.svg?v=2" /><img src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/about-light.svg?v=2" width="173" alt="About Me"></picture></a>
</h2>

I’m an **Analyst Programmer** in Hong Kong. I design APIs and databases, develop mobile and web applications, and support them in production.

For a bilingual booking app, I put the booking rules in a shared API so that an appointment under one brand counts towards the customer’s limit across both. In purchasing, I built a workflow that sends amended orders back for approval and keeps each decision on record.

<h2><a href="https://nc-s.github.io/?lang=en#projects"><picture><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/featured-dark.svg?v=2" /><img src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/featured-light.svg?v=2" width="317" alt="Featured Projects"></picture></a>
</h2>

### [System Observatory](https://nc-s.github.io/system-observatory/?lang=en#guide)

Checkout slows down while sign-in stays healthy. Trace `POST /v1/orders` through Gateway, Checkout and Postgres in a six-service simulation. Compare the time each service spends doing its own work to see where the delay starts.

<p><a href="https://nc-s.github.io/system-observatory/?lang=en#guide" target="_blank" rel="noopener noreferrer"><img width="100%" src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/observatory.svg" alt="System Observatory · Map of six simulated services and their response times"></a></p>

[Guided diagnosis](https://nc-s.github.io/system-observatory/?lang=en#guide) · [Engineering Notes](https://nc-s.github.io/?lang=en#inside-observatory "Why total time can hide the bottleneck") · [Trace selection tests](https://github.com/NC-s/NC-s.github.io/blob/main/system-observatory/tests/guide.test.cjs)

### [SQL Query Visualiser](https://nc-s.github.io/sql-query-visualiser/?lang=en&scenario=lookup&min=910&section=compare&planA=narrow&planB=covered&control=1)

For the same 712 orders, SQL Server 2022 chose a table scan at **90 logical reads** when only a non-covering index was available. Adding a covering index brought that to **6**. Forcing the first index took **717** because SQL Server had to look up each matching row.

[Compare plans](https://nc-s.github.io/sql-query-visualiser/?lang=en&scenario=lookup&min=910&section=compare&planA=narrow&planB=covered&control=1) · [Engineering notes](https://nc-s.github.io/?lang=en#inside-sql) · [Reproduce the experiment](https://github.com/NC-s/sql-query-visualiser/blob/main/sql/verify-910-control.sql)

### [Transaction Playground](https://nc-s.github.io/transaction-playground/?lang=en&scenario=compensation&strategy=refund-lost&recovery=crashed&step=5)

A customer pays $40 but gets no ticket. If the order status is still unknown, the worker waits. Once cancellation is confirmed, it can safely retry the refund with the same key if the provider’s reply goes missing. The simulated provider records **one refund for two requests**.

[Resume the failed checkout](https://nc-s.github.io/transaction-playground/?lang=en&scenario=compensation&strategy=refund-lost&recovery=crashed&step=5) · [Try an unconfirmed cancellation](https://nc-s.github.io/transaction-playground/?lang=en&scenario=compensation&strategy=refund-lost&recovery=before-cancel&step=5) · [25 PostgreSQL checks](https://github.com/NC-s/NC-s.github.io/blob/main/docs/demos/postgres-17.txt) · [Reconciliation tests](https://github.com/NC-s/transaction-playground/blob/main/tests/postgres.py)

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

- [**Mobile**](https://nc-s.github.io/?lang=en#skill-mobile) · Built QR check-in and rescheduling for iOS and Android with React Native, Expo and TypeScript. The shared Node.js API checks for conflicting appointments.
- [**Web**](https://nc-s.github.io/?lang=en#skill-web) and [**data**](https://nc-s.github.io/?lang=en#skill-data) · Developed purchasing, invoicing and CRM workflows with Vue, PHP, Laravel and CodeIgniter. Wrote 19 SQL Server regression scenarios covering inventory changes, including item removal and retries.
- [**Cloud**](https://nc-s.github.io/?lang=en#skill-cloud) and [**integrations**](https://nc-s.github.io/?lang=en#skill-backend) · Deployed the booking API on EC2 with PostgreSQL on RDS for user acceptance testing. Integrated Google Calendar for appointments, Microsoft Graph for email and FCM for notifications.
- [**Testing & QA**](https://nc-s.github.io/?lang=en#skill-testing) · Covered web workflows with Playwright. Tested the mobile app through Google Play internal testing and the iOS Simulator.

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
