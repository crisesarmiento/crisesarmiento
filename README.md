<!-- Profile README for @crisesarmiento -->

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
    <img alt="Cristian Sarmiento. Software engineer. I used to operate satellites; now I build tools that show what AI agents actually did." src="assets/header-dark.svg" width="860">
  </picture>
</p>

<p align="center"><strong>Software engineer · Córdoba, Argentina · AI-assisted engineering</strong></p>

<p align="center">
  <a href="https://linkedin.com/in/cristianesarmiento">LinkedIn</a> ·
  <a href="https://cristiansarmiento.substack.com">Substack</a> ·
  <a href="https://x.com/crisesarmiento">X</a> ·
  <a href="https://github.com/sponsors/crisesarmiento">Sponsor</a> ·
  <a href="https://ko-fi.com/cristiansarmiento">Ko-fi</a>
</p>

I'm Cristian, a software engineer in Córdoba, Argentina, with 12+ years of shipping software.
The first seven were at INVAP, on satellite missions. Since then I've built backends,
full-stack apps and test infrastructure, mostly in healthcare and logistics. These days most of my work is making AI-assisted engineering
reliable: tools that show what an agent actually did, and workflows that don't hide failures.

## Now

- Leading AI-assisted engineering and delivery at a software consultancy.
- Building **Route** on nights and weekends.
- Running OpenCode and Orca workflows on Linux (Omarchy) and macOS, with my stack versioned in [cstack](https://github.com/crisesarmiento/cstack).
- Working on agent tools: webhook routing with [hookroute](https://github.com/crisesarmiento/hookroute) (CLI, Orca plugin, and PR event routing), and early-stage safety checks with [opencode-safety-gate](https://github.com/crisesarmiento/opencode-safety-gate) (pre-0.1).

## Projects

### Dev tools / AI

#### [Route](https://github.com/crisesarmiento/useroute) · honest model routing observability
A local-first dashboard for [OpenCode](https://opencode.ai) routing. It shows the suggestions,
context, routes, usage and errors that the logs can actually prove, and nothing more.

- Unknown is shown as unknown, never as zero. Partial and missing data have their own states.
- Demo data is always labeled `DEMO`.
- Binds to `127.0.0.1` only, no telemetry, and never reads credential files.

`TypeScript` · `Bun` · `Electron` · MIT

#### [cstack](https://github.com/crisesarmiento/cstack)
A versioned AI coding stack — skills, principles, rules, and OpenCode/slim presets.

`Python` · MIT

#### [hookroute](https://github.com/crisesarmiento/hookroute)
A local, stateless webhook router for coding agents, with a CLI, an Orca plugin, and PR event routing by repo, state and conditions, with dedupe and cooldown. OpenCode adapter planned.

`Python` · MIT

#### [opencode-safety-gate](https://github.com/crisesarmiento/opencode-safety-gate)
A configurable, fail-closed OpenCode plugin for allow / ask / deny checks on shell commands and agent edits. Pre-0.1, with a spec and test cases; implementation proceeds through small issues, one PR each. Independent community project, not official OpenCode.

### Space simulation

#### [Starship Flight 15 sim](https://github.com/crisesarmiento/starship-flight-15-sim) · unofficial · [Live demo](https://crisesarmiento.github.io/starship-flight-15-sim/)
An interactive three.js walkthrough of Starship Flight 15 built from public data: launch,
hot staging, boostback, live osculating orbit, Starlink deployment and the tower catch.
Every telemetry value carries its source and a confidence level
(official, reported, estimated, computed, interpolated).

> Educational approximation. Not affiliated with or endorsed by SpaceX.

`TypeScript` · `three.js` · `WebGL` · MIT

### Civic

#### [Mirador Cívico Córdoba](https://crisesarmiento.github.io/mirador-civico-cba/) · unofficial civic project
A static site exploring public budget-execution data of the Province of Córdoba.
DuckDB, Parquet and Astro. Not an official government site.
([code](https://github.com/crisesarmiento/mirador-civico-cba))

`Python` · `DuckDB` · MIT

### Omarchy / Linux

- [omarchy-elgato-camerahub](https://github.com/crisesarmiento/omarchy-elgato-camerahub): Omarchy bar plugin for Elgato camera controls and iPhone (EpocCam over Wi-Fi) as a Linux webcam.
- [omarchy-mgame-mixer](https://github.com/crisesarmiento/omarchy-mgame-mixer): Omarchy bar widget for the M-Audio M-Game RGB Dual.
- [imac-2010-omarchy](https://github.com/crisesarmiento/imac-2010-omarchy): notes, fixes, and tools for running Omarchy on a mid-2010 iMac (iMac11,2). Unofficial.

<details>
<summary>Other public repos</summary>

- [repo-template](https://github.com/crisesarmiento/repo-template): a template for my repos — labels, issue and PR templates, community files and setup docs.
- [opencode-context-usage](https://github.com/crisesarmiento/opencode-context-usage): a `/context` command for OpenCode that shows what's eating your context window.
- [TestSense](https://github.com/crisesarmiento/testsense): AI-assisted test gap analysis for TypeScript codebases. An early 2023 experiment, now paused.
- [invoice-scope](https://github.com/crisesarmiento/invoice-scope): invoice generator for contractors (Next.js, Prisma, Postgres, one-command Docker boot).
- [anno-1800-expert-buddy](https://github.com/crisesarmiento/anno-1800-expert-buddy): a local web app and Spanish-language desktop companion for an Anno 1800 campaign.

</details>

## Mission Control

These panels are generated from my GitHub data and committed to this repository by a daily Action. They are not live remote widgets. Private contribution counts appear only as a total. Private off-hours work is omitted, not shown as zero.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mission-control/telemetry-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/mission-control/telemetry-light.svg">
    <img alt="Mission Control telemetry: 2026 contributions, commits, pull requests, issues, current streak and public repos, plus a public-versus-private history." src="assets/mission-control/telemetry-dark.svg" width="860">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mission-control/ground-track-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/mission-control/ground-track-light.svg">
    <img alt="Ground track of the last 365 days of GitHub contributions, with weekly signal, a daily heatmap and the current streak." src="assets/mission-control/ground-track-dark.svg" width="860">
  </picture>
</p>

<details>
<summary>More panels: flight log and language spectrum</summary>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mission-control/flight-log-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/mission-control/flight-log-light.svg">
    <img alt="Flight log of recent public GitHub events." src="assets/mission-control/flight-log-dark.svg" width="860">
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/mission-control/spectrum-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/mission-control/spectrum-light.svg">
    <img alt="Language spectrum of public owned repositories, by source bytes." src="assets/mission-control/spectrum-dark.svg" width="860">
  </picture>
</p>

</details>

<details>
<summary>Background and toolbox</summary>

### Background

- **INVAP, 2013–2019, on site at CONAE (SAOCOM mission support).** I built the SAOCOM Mission Simulator (C++ core, Python + Qt GUI, and the API between them).
  I ran power-subsystem operations for ARSAT-1 and ARSAT-2 during launch and orbit maneuvers,
  monitored SAOCOM-1A/1B thermal, and wrote telemetry analysis tools.
- **Healthcare and logistics, 2019–2025.** Four years at a major US healthcare company, where I started as a developer and ended up leading the team,
  building serverless APIs and micro frontends on AWS under SOC 2 / HIPAA. I also built a Cypress
  QA framework from scratch that 40+ people still use, a constraint-based therapy scheduler for a US autism therapy center
  (Python, PuLP/HiGHS), and a rebuild of the tracking extranet for a major Argentine logistics company.
- **AI work, 2026.** Prompt design and code review on AI projects through a US tech talent platform.
- **Early career, 2008–2013.** Help desk, then QA, including QC at Globant (Playdom/Disney).

### Toolbox

TypeScript · Python · Node/NestJS · FastAPI · React/Next.js · PostgreSQL · AWS · Terraform ·
Playwright/Cypress · C++ when it's earned · OpenCode and agent workflows

</details>

## Off-hours

I'm building a city builder in Godot at [Palehour](https://palehour.github.io/), my small game studio (private for now, just for fun), and my cats supervise.

<a href="https://palehour.github.io/"><img src="assets/palehour-banner.jpg" alt="Palehour: a pale crescent arc over dark fog, with the word PALEHOUR below" width="480"></a>
