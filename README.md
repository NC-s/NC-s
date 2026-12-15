<a href="https://nc-s.github.io/"><img width="100%" src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/harbour.svg" alt="NC-s · Full-stack developer in Hong Kong. Open the interactive Victoria Harbour skyline."></a>

[Portfolio](https://nc-s.github.io/) · [Harbour Lab](https://nc-s.github.io/#lab) · [繁體中文](https://github.com/NC-s/NC-s/blob/profile/README.zh-Hant.md)

I build **mobile booking apps and retail systems** in Hong Kong. Most of that work lives in private repositories.

One booking calendar used to fetch availability separately for each consultant. I cut **6 API calls to 1**. In acceptance testing, the JSON response was **98.7% smaller** and the first available slot stayed the same for all six consultants.

After hours, I write game logic in **Rust**, explore **3D character modelling** in Blender and [make it rain over Victoria Harbour](https://nc-s.github.io/rain.html).

<picture>
  <source media="(max-width: 760px)" srcset="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/tools-mobile.svg">
  <img width="100%" src="https://raw.githubusercontent.com/NC-s/NC-s/profile/assets/tools.svg" alt="My toolkit · Codex, Cursor, Claude Code, VS Code, n8n, Python, React Native, Expo, TypeScript, Expo Router, Xcode Simulator, React, Vue, Node.js, FastAPI, PHP, Laravel, CodeIgniter, SQL Server, PostgreSQL, MySQL, AWS, Docker, Playwright, Blender, Live2D, VTube Studio, ComfyUI, OpenPose, Figma, Rust, C++, Raspberry Pi, LoRa, Sigfox, AVR and ARM">
</picture>

<details>
<summary><strong>Inside my toolkit</strong> · From QR check-in to talking avatars</summary>

- **Mobile** · I built a bilingual React Native app with TypeScript, Expo and Expo Router. I added QR check-in, tested calendar sync on Android, distributed internal builds through Google Play and used the iOS Simulator for iPhone workflows.
- **Retail and data** · I work on PHP, Laravel, CodeIgniter and Vue applications. For a purchase order workflow, I made edits trigger a fresh review and prevented duplicate submissions. I check stock changes and retries with SQL Server regression tests.
- **Development** · I use Codex, Cursor and Claude Code to follow unfamiliar code paths, split changes into small diffs and write regression tests. My day-to-day tools include VS Code, GitHub, GitLab, Playwright, Jira and Figma.
- **Cloud and integrations** · I deployed a Node.js API on EC2 with PostgreSQL on Amazon RDS. Other integrations include Google Calendar, Microsoft Graph, FCM and Expo push notifications.
- **Characters and voice** · I connected a Japanese-speaking assistant to VOICEVOX in Docker and animated a Live2D character in VTube Studio. I also explore Blender rigging and pose control with ComfyUI, ControlNet and OpenPose.
- **Hardware and maps** · I built a location tracker using Sigfox, LoRa and a Raspberry Pi. It recorded positions in MySQL and MariaDB and plotted updates on Google Maps.

</details>

## Harbour Lab

The skyline above started as an 800 × 340 canvas. Pick a scene below to play with colour, motion, type or sound.

<p>
  <a href="https://nc-s.github.io/colour.html"><img width="19%" src="https://raw.githubusercontent.com/NC-s/NC-s.github.io/main/covers/colour.svg" alt="Colour Index"></a>
  <a href="https://nc-s.github.io/motion.html"><img width="19%" src="https://raw.githubusercontent.com/NC-s/NC-s.github.io/main/covers/motion.svg" alt="Motion Studies"></a>
  <a href="https://nc-s.github.io/rain.html"><img width="19%" src="https://raw.githubusercontent.com/NC-s/NC-s.github.io/main/covers/rain.png" alt="Harbour Rain"></a>
  <a href="https://nc-s.github.io/material.html"><img width="19%" src="https://raw.githubusercontent.com/NC-s/NC-s.github.io/main/covers/material.svg" alt="Material Studies"></a>
  <a href="https://nc-s.github.io/type.html"><img width="19%" src="https://raw.githubusercontent.com/NC-s/NC-s.github.io/main/covers/type.svg" alt="Dot Foundry"></a>
</p>

- [Colour Index](https://nc-s.github.io/colour.html) — Compare 50 shades, check contrast and copy CSS variables.
- [Motion Studies](https://nc-s.github.io/motion.html) — Try 16 interactions, from a springy switch to a magnetic dot grid.
- [Harbour Rain](https://nc-s.github.io/rain.html) — Turn the skyline into a dot matrix, change the wind and listen to the rain.
- [Material Studies](https://nc-s.github.io/material.html) — See how a focus timer changes with glass, paper, opal and contour lines.
- [Dot Foundry](https://nc-s.github.io/type.html) — Turn a line of text into a moving dot poster and export a PNG.

[Explore the source](https://github.com/NC-s/NC-s.github.io) · [Skyline renderer](https://github.com/NC-s/NC-s.github.io/blob/main/harbour.js) · [Rain and audio](https://github.com/NC-s/NC-s.github.io/blob/main/rain.js)

## Data visualisation

[Trading telemetry](https://github.com/NC-s/Full-Stack-Website-with-Vue-React-and-D3.js-or-Chart.js) follows latency and throughput across four simulated services. Python generates the samples, Express serves them and Vue plots the results.

Two smaller Streamlit projects explore [airline sentiment](https://github.com/NC-s/Streamlit-Python-02) and [traffic collisions in New York City](https://github.com/NC-s/Streamlit-Python-01).
