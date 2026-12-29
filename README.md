<p align="center">
  <img src="assets/terminal.svg" width="100%" alt="Shaurya Shakya: software engineer, CSE at IIIT Bhagalpur 2027. SWE intern at Travafa, founder of Army Medicine Supplier."/>
</p>

<p align="center">
  <a href="https://shaurya-8055.github.io/"><img src="https://img.shields.io/badge/portfolio-shaurya--8055.github.io-f0883e?style=for-the-badge&logo=githubpages&logoColor=white&labelColor=0d1117" alt="Portfolio"/></a>
  <a href="https://www.linkedin.com/in/shaurya-shakya8055"><img src="https://img.shields.io/badge/linkedin-shaurya--shakya8055-0a66c2?style=for-the-badge&logo=linkedin&logoColor=white&labelColor=0d1117" alt="LinkedIn"/></a>
  <a href="mailto:iiitianshauryashakya8055@gmail.com"><img src="https://img.shields.io/badge/email-say%20hi-3fb950?style=for-the-badge&logo=gmail&logoColor=white&labelColor=0d1117" alt="Email"/></a>
  <a href="https://www.codechef.com/users/shaurya_8055"><img src="https://img.shields.io/badge/codechef-3%E2%98%85%20%C2%B7%201613-8b5a2b?style=for-the-badge&logo=codechef&logoColor=white&labelColor=0d1117" alt="CodeChef 3 star, peak 1613"/></a>
</p>

## `~/now`

**Software Engineer Intern @ [Travafa](https://travafa.com)** (Pirtztel Technologies) · Dec 2025 → present · remote

```text
682 commits · 8 repos · Next.js web + Flutter app + Django + Go services
```

- **travafa.com** (Next.js, React): built Explore, Profile, trip chat, AI and manual trip creation, itineraries and Group Travel, plus the interactive **3D globe** with route arcs, journal pins and lit countries
- **Flutter app** (Play Store + App Store): shipped the read-only **offline layer**, then rebuilt its sync on bounded concurrency after it tripped the server's rate limiter; manual trip planning with Google Places; live-tracking map that groups people standing together into one multi-face pin; P0 fixes across three QA rounds
- **Payment service** (Go): built the core of a shared service for Razorpay: authenticated **gRPC** with protobuf, webhook signature verification and a **transactional outbox** on GCP Pub/Sub (~7.6K hand-written lines)
- **Wallet ledger**: audited it and closed two money-correctness bugs before release, including a refund that could double-credit an order

## `~/projects`

<table>
<tr>
<td width="50%" valign="top">

### [SynClock](https://github.com/shaurya-8055/synclock-app)
<a href="https://play.google.com/store/apps/details?id=com.synclock.app"><img src="https://img.shields.io/badge/live-Google%20Play-3fb950?style=flat-square&logo=googleplay&logoColor=white" alt="Live on Google Play"/></a>

Reminders you type or say in English or Hindi. They ring on time even offline, and you can share them with family or a team and see when they're done.

`Flutter` `Riverpod` `NestJS` `libSQL` `Gemini` `FCM`

</td>
<td width="50%" valign="top">

### [Army Medicine Supplier](https://armymedicinesupplier.in)
<a href="https://armymedicinesupplier.in"><img src="https://img.shields.io/badge/live-armymedicinesupplier.in-3fb950?style=flat-square" alt="Live site"/></a> <img src="https://img.shields.io/badge/role-founder-f0883e?style=flat-square" alt="Founder"/>

Live e-pharmacy for ECHS families: a 15-state order lifecycle, Razorpay and cash on delivery, pharmacist chat on every order, English and Hindi.

`Next.js` `NestJS` `PostgreSQL` `Prisma` `Redis` `BullMQ` `Oracle Cloud`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [SnapFloat](https://github.com/shaurya-8055/snapfloat)
<img src="https://img.shields.io/github/stars/shaurya-8055/snapfloat?style=flat-square&label=stars&color=58a6ff" alt="Stars"/> <img src="https://img.shields.io/badge/open%20source-MIT-58a6ff?style=flat-square" alt="Open source"/>

Screenshots that float, then disappear, on Linux and Windows. Markup, private-info blur, OCR, QR codes, scrolling capture and screen recording. Runs on GNOME Wayland through a small Shell extension.

`Python` `GNOME Shell` `AppImage` `Scoop`

</td>
<td width="50%" valign="top">

### [Telemed](https://github.com/SIH2025PS18/QBIT012025) · Smart India Hackathon 2025
<img src="https://img.shields.io/badge/role-team%20lead%20(6)-f0883e?style=flat-square" alt="Team lead of 6"/>

Multilingual telemedicine for 173 villages around Nabha: offline-first Flutter patient app, React doctor and pharmacy dashboards, WebRTC video consults.

`Flutter` `SQLite` `React` `Node.js` `MongoDB` `WebRTC`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [QuickGo](https://github.com/shaurya-8055/QUICKGO)

Three Flutter apps (customer, worker, admin) on one backend, with role-based JWT auth, OTP sign-in, Stripe payments and push notifications.

`Flutter` `Node.js` `Express` `MongoDB` `Stripe`

</td>
<td width="50%" valign="top">

### [Diabetic Retinopathy Grading](https://github.com/shaurya-8055/diabetic-retinopathy-grading)
<img src="https://img.shields.io/badge/team-of%204-8b949e?style=flat-square" alt="Team of 4"/>

Grading retinal images by severity with an ordinal ViT-B/16 + ResNet-50 ensemble, trained on Kaggle's free tier.

`PyTorch` `ViT` `ResNet` `Kaggle`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### [Shopfront](https://github.com/shaurya-8055/shopfront)
<a href="https://poojabookdipo.armymedicinesupplier.in"><img src="https://img.shields.io/badge/live-poojabookdipo-3fb950?style=flat-square" alt="Live site"/></a>

Catalogue and price display for my family's shop: a Go API with 36 routes and 159 Go tests, and a native Android app that works offline.

`Go` `SQLite` `Kotlin` `Jetpack Compose` `Room` `WorkManager`

</td>
</tr>
</table>

## `~/open-source`

| Contribution | Project | Stars | Status |
|---|---|---|---|
| [Keep English (UK) after restarting the app](https://github.com/immich-app/immich/pull/34071) | Immich (self-hosted photos) | <img src="https://img.shields.io/github/stars/immich-app/immich?style=flat-square&label=%E2%98%85&color=e3b341" alt="immich-app/immich stars"/> | <img src="https://img.shields.io/badge/merged-blueviolet?style=flat-square" alt="PR state"/> |
| [Keep deleted photos out of search results](https://github.com/immich-app/immich/pull/34256) | Immich (self-hosted photos) | <img src="https://img.shields.io/github/stars/immich-app/immich?style=flat-square&label=%E2%98%85&color=e3b341" alt="immich-app/immich stars"/> | <img src="https://img.shields.io/badge/merged-blueviolet?style=flat-square" alt="PR state"/> |
| [Open PDFs in the built-in preview (run it on the server)](https://github.com/coder/code-server/pull/8212) | code-server (VS Code in the browser) | <img src="https://img.shields.io/github/stars/coder/code-server?style=flat-square&label=%E2%98%85&color=e3b341" alt="coder/code-server stars"/> | <img src="https://img.shields.io/badge/merged-blueviolet?style=flat-square" alt="PR state"/> |
| [Test that clearing the autocomplete from code empties its text](https://github.com/vuetifyjs/vuetify/pull/23574) | Vuetify (Vue UI library) | <img src="https://img.shields.io/github/stars/vuetifyjs/vuetify?style=flat-square&label=%E2%98%85&color=e3b341" alt="vuetifyjs/vuetify stars"/> | <img src="https://img.shields.io/badge/merged-blueviolet?style=flat-square" alt="PR state"/> |
| [Make the in-app source web page follow the app theme](https://github.com/ImranR98/Obtainium/pull/3618) | Obtainium (Android app updater) | <img src="https://img.shields.io/github/stars/ImranR98/Obtainium?style=flat-square&label=%E2%98%85&color=e3b341" alt="ImranR98/Obtainium stars"/> | <img src="https://img.shields.io/badge/merged-blueviolet?style=flat-square" alt="PR state"/> |
| [Show install errors when updating from the apps list](https://github.com/ImranR98/Obtainium/pull/3622) | Obtainium (Android app updater) | <img src="https://img.shields.io/github/stars/ImranR98/Obtainium?style=flat-square&label=%E2%98%85&color=e3b341" alt="ImranR98/Obtainium stars"/> | <img src="https://img.shields.io/badge/merged-blueviolet?style=flat-square" alt="PR state"/> |
| [Prefer an exact locale match over a broader one](https://github.com/aissat/easy_localization/pull/793) | easy_localization (Flutter i18n) | <img src="https://img.shields.io/github/stars/aissat/easy_localization?style=flat-square&label=%E2%98%85&color=e3b341" alt="aissat/easy_localization stars"/> | <img src="https://img.shields.io/badge/merged-blueviolet?style=flat-square" alt="PR state"/> |
| [Reported a secret leak in the log (fixed by the maintainer)](https://github.com/go-task/task/issues/3154) | go-task (task runner) | <img src="https://img.shields.io/github/stars/go-task/task?style=flat-square&label=%E2%98%85&color=e3b341" alt="go-task/task stars"/> | <img src="https://img.shields.io/github/issues/detail/state/go-task/task/3154?style=flat-square&label=" alt="Issue state"/> |
| [Add SnapFloat to winget](https://github.com/microsoft/winget-pkgs/pull/455524) | Windows Package Manager | <img src="https://img.shields.io/github/stars/microsoft/winget-pkgs?style=flat-square&label=%E2%98%85&color=e3b341" alt="microsoft/winget-pkgs stars"/> | <img src="https://img.shields.io/github/pulls/detail/state/microsoft/winget-pkgs/455524?style=flat-square&label=" alt="PR state"/> |
| Search, dark mode and multi-language for [wallpaper_app](https://github.com/OPCODE-Open-Spring-Fest/wallpaper_app/pulls?q=is%3Apr+author%3Ashaurya-8055+is%3Amerged); game physics for [flappy](https://github.com/OPCODE-Open-Spring-Fest/flappy/pull/19) | Open Spring Fest 2025 | – | <img src="https://img.shields.io/badge/5%20merged-8957e5?style=flat-square" alt="5 merged"/> |

## `~/stack`

<table>
<tr><td align="right"><code>mobile</code></td><td><img height="40" src="https://skillicons.dev/icons?i=flutter,dart,androidstudio,firebase&theme=dark" alt="Flutter, Dart, Android Studio, Firebase"/></td></tr>
<tr><td align="right"><code>web</code></td><td><img height="40" src="https://skillicons.dev/icons?i=ts,nextjs,react,tailwind&theme=dark" alt="TypeScript, Next.js, React, Tailwind"/></td></tr>
<tr><td align="right"><code>backend</code></td><td><img height="40" src="https://skillicons.dev/icons?i=go,nodejs,nestjs,python,django&theme=dark" alt="Go, Node.js, NestJS, Python, Django"/></td></tr>
<tr><td align="right"><code>data</code></td><td><img height="40" src="https://skillicons.dev/icons?i=postgres,prisma,mongodb,redis&theme=dark" alt="PostgreSQL, Prisma, MongoDB, Redis"/></td></tr>
<tr><td align="right"><code>infra</code></td><td><img height="40" src="https://skillicons.dev/icons?i=docker,aws,gcp,githubactions,linux&theme=dark" alt="Docker, AWS, GCP, GitHub Actions, Linux"/></td></tr>
<tr><td align="right"><code>also</code></td><td><code>gRPC</code> <code>Protobuf</code> <code>Pub/Sub</code> <code>Socket.IO</code> <code>BullMQ</code> <code>Riverpod</code> <code>Drift/SQLite</code> <code>Sentry</code></td></tr>
</table>

## `~/achievements`

<table>
<tr>
<td align="center" width="50%"><a href="https://www.codechef.com/users/shaurya_8055"><img src="https://img.shields.io/badge/CodeChef-3%E2%98%85-8b5a2b?style=for-the-badge&logo=codechef&logoColor=white&labelColor=0d1117" alt="CodeChef 3 star"/></a><br/><b>peak rating 1613</b><br/><sub>top 2.5% in Starters 169</sub></td>
<td align="center" width="50%"><a href="https://github.com/SIH2025PS18/QBIT012025"><img src="https://img.shields.io/badge/SIH-2025-f0883e?style=for-the-badge&logo=rocket&logoColor=white&labelColor=0d1117" alt="Smart India Hackathon 2025"/></a><br/><b>team lead, Team QBIT (6)</b><br/><sub>built Telemed for 173 villages around Nabha</sub></td>
</tr>
<tr>
<td align="center" width="50%"><img src="https://img.shields.io/badge/ServiceNow-CSA%20%C2%B7%20CAD-62d84e?style=for-the-badge&logo=servicenow&logoColor=white&labelColor=0d1117" alt="ServiceNow CSA and CAD"/><br/><b>2 ServiceNow certifications</b><br/><sub>Certified System Administrator · Certified Application Developer</sub></td>
<td align="center" width="50%"><img src="https://img.shields.io/badge/mentor-30%2B%20students-58a6ff?style=for-the-badge&logo=googleclassroom&logoColor=white&labelColor=0d1117" alt="Mentor"/><br/><b>mentored 5 juniors</b><br/><sub>ran workshops for 30+ students · Cisco Introduction to Cybersecurity</sub></td>
</tr>
</table>

## `~/activity`

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/shaurya-8055/shaurya-8055/output/github-snake-dark.svg"/>
  <img width="100%" src="https://raw.githubusercontent.com/shaurya-8055/shaurya-8055/output/github-snake.svg" alt="Contribution graph being eaten by a snake"/>
</picture>

<p align="center">
  <img height="150" src="https://streak-stats.demolab.com/?user=shaurya-8055&theme=github-dark-blue&hide_border=true" alt="GitHub streak"/>
</p>
