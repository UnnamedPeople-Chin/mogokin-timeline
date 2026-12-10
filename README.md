<div align="center">

  <img src="docs/logo_mogokin_red.png" alt="MOGOKIN Logo" width="76" />

  <h1>MOGOKIN Project Hub &amp; Progress Timeline</h1>

  <p><strong>PBL-202601-07 (Politeknik Negeri Semarang) · Public Engineering Timeline, Quick Shortcuts, Module Matrix &amp; Team Contribution Ledger.</strong></p>

  <p>
    <a href="https://unnamedpeople-chin.github.io/mogokin-timeline/"><img src="https://img.shields.io/badge/Live_Timeline-GitHub_Pages-DC2626?style=for-the-badge&logo=github&logoColor=white" alt="Live Timeline on GitHub Pages" /></a>
    <a href="https://git.informatikapolines.id/kai/mogokin-web-laravel/releases/tag/v1.6.27"><img src="https://img.shields.io/badge/Backend_Release-v1.6.27-16A34A?style=for-the-badge&logo=gitea&logoColor=white" alt="Backend v1.6.27 (Gitea)" /></a>
    <a href="https://git.informatikapolines.id/kai/mogokin-mobile-flutter/releases/tag/v1.6.22"><img src="https://img.shields.io/badge/Mobile_APK-v1.6.22%2B35-16A34A?style=for-the-badge&logo=gitea&logoColor=white" alt="Mobile v1.6.22+35 Release (Gitea)" /></a>
    <a href="https://www.figma.com/design/O49bK7rqAGgCQ2A5ng9vdm/MOGOKIN?node-id=0-1"><img src="https://img.shields.io/badge/UI%2FUX-Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white" alt="Figma MOGOKIN" /></a>
    <img src="https://img.shields.io/badge/UAS_Progress-98%25-22C55E?style=for-the-badge" alt="UAS Functional Progress 98%" />
  </p>

</div>

---

## Live Preview (`v1.6.27` / `v1.6.22+35` per 11 Desember 2026)

Open the live page at **[unnamedpeople-chin.github.io/mogokin-timeline](https://unnamedpeople-chin.github.io/mogokin-timeline/)**:

<p align="center">
  <img src="docs/timeline-preview.png" alt="MOGOKIN Public Timeline Preview" width="100%" style="border-radius: 12px;" />
</p>

---

## Quick Shortcuts

| Resource | Link | Details |
| :--- | :--- | :--- |
| **Live Public Timeline** | [unnamedpeople-chin.github.io/mogokin-timeline](https://unnamedpeople-chin.github.io/mogokin-timeline/) | GitHub Pages (Light/Dark theme + A4 Print) |
| **Android APK Release (`v1.6.22+35`)** | [Gitea Primary (`34.53 MB`, `arm64-v8a`)](https://git.informatikapolines.id/kai/mogokin-mobile-flutter/releases/download/v1.6.22/mogokin-v1.6.22%2B35-release.apk) &middot; [GitHub Mirror](https://github.com/UnnamedPeople-Chin/mogokin-app/releases/download/v1.6.22/mogokin-v1.6.22%2B35-release.apk) | Connected to live Azure 24/7 API + In-App Auto-Update (`mogokin-b35.apk`) + 3 Motion Quick Wins (`#259`) + Legacy Test Alignment (`#261`) |
| **Web Admin Portal (Azure Live)** | [mogokin-api.indonesiacentral.cloudapp.azure.com](https://mogokin-api.indonesiacentral.cloudapp.azure.com/admin/login) | Live `v1.6.27` deployed on Dokploy Azure (Atomic Nginx L7 Rate Limiter, Concurrency Safety, Proactive Alerting `#180`/`#181`/`#183`, `RUN 3: PASSED`) |
| **Figma UI/UX Design System** | [Figma MOGOKIN](https://www.figma.com/design/O49bK7rqAGgCQ2A5ng9vdm/MOGOKIN?node-id=0-1) | Pengendara &amp; Mitra mobile screens |
| **Google Drive Simulasi Lapangan** | [Folder Simulasi MOGOKIN](https://drive.google.com/drive/folders/1RGNTrlo4llruNVqOFL6RPFulBv8BNnAs?usp=drive_link) | Rekaman Admin, Mitra &amp; User |
| **Gitea Backend (Primary Polines)** | [kai/mogokin-web-laravel](https://git.informatikapolines.id/kai/mogokin-web-laravel) &middot; [Releases (`v1.6.27`)](https://git.informatikapolines.id/kai/mogokin-web-laravel/releases/tag/v1.6.27) | `433` commits on `main`, `349/349` PHPUnit, `0` open issues, Dokploy source |
| **Gitea Mobile (Primary Polines)** | [kai/mogokin-mobile-flutter](https://git.informatikapolines.id/kai/mogokin-mobile-flutter) &middot; [Releases (`v1.6.22+35`)](https://git.informatikapolines.id/kai/mogokin-mobile-flutter/releases/tag/v1.6.22) | `610` commits on `main`, `111` test suites |
| **GitHub Releases (Mirrors)** | [Backend `v1.6.27`](https://github.com/nzrlfrrs/MOGOKIN_backend/releases/tag/v1.6.27) &middot; [Mobile `v1.6.22+35`](https://github.com/UnnamedPeople-Chin/mogokin-app/releases/tag/v1.6.22) | Backup mirror &amp; public APK download |

---

## What Is Tracked Here
- **Quick Shortcuts Hub (`00`)**: 10 direct links to the live APK download, Azure Web Admin SPA, Figma design file, Google Drive field recordings, Gitea primary repos, GitHub mirrors/releases, and live API healthcheck.
- **Team Commit & PR Ledger (`01`)**: Real `git shortlog -sne main` counts and merged Pull Requests for all 4 PBL members across both `mogokin-web-laravel` (`433` commits on `main`) and `mogokin-mobile-flutter` (`610` commits on `main`).
- **7 RPP Module Matrix (`02`, M1 to M7)**: End-to-end completion status across Backend API, Mobile Flutter, and Web Admin SPA layers (`98%` functional progress, `0` open issues on Backend, `0` open coding issues and `0` open PRs across both repos).
- **Chronological Release & Audit History (`03`)**: Reorderable timeline (`Terbaru Dulu` / `Kronologis`) from initial API integration (`27 Okt`) through UTS evaluation, Azure 24/7 Dokploy deployment, `v1.6.23` / `v1.6.19+32` **In-App Auto-Update**, `v1.6.20+33` (**Radar Dispatch Splash** &amp; **BREAK Resilience**), `v1.6.21+34` (**Workshop Filter Sheet** &amp; **Hard Motion Overhaul**), `v1.6.24` / `v1.6.22+35` (**3 Motion Quick Wins**, **UAS Roleplay Demo Script**, &amp; **Azure Auto-Update `mogokin-b35.apk`**), hingga rilis **Backend `v1.6.25`-`v1.6.27` Pre-Launch Hardening, Atomic Nginx Edge Rate Limiter &amp; Live `RUN 3: PASSED`** (`#180`, `#181`, `#183`, PR `#182`/`#184`/`#185`: defense-in-depth rate limiting, concurrency safety `register` &amp; `service_code`, CSPRNG `random_int()`, scoped Nginx `25M/105M` + PHP-FPM `24` worker, proactive slow-request/5xx alerting, `349/349` PHPUnit / `3.012` asersi, 150 paralel stress-test **`PASSED`** dengan penurunan p95 6,8x, &amp; `docs/PRELAUNCH_READINESS_REPORT.md`) oleh Rangga &amp; Ifa (`0 Open Issue` Backend &amp; `0 Open PR` di kedua repo per `11 Des 2026`).
