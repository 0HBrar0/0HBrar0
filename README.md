<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/header-light.svg">
  <img alt="0HBrar0 — systems, automation, experiments. A signal line branching into three projects: tell-my-pc, clawdkin and world-line." src="assets/header-dark.svg" width="100%">
</picture>

I like finding out how systems actually work, then building something small and real on top of them. Lately that means AI agents that run safely on my own machine, browser apps that explain complicated things, and anything that connects software to the physical world.

Computer Systems Technician graduate from Humber Polytechnic, working toward cloud infrastructure, security and systems roles.

<br>

## Selected work

### [tell-my-pc](https://github.com/0HBrar0/tell-my-pc) &nbsp;·&nbsp; <sub>Python · v1.3.0</sub>

Say *"Hey Siri, Tell Claude"*, dictate a task, put the phone away. A self-hosted daemon runs it with Claude Code on its own git branch and pushes a short report back to the phone.

The interesting part is containment: every tool call passes through a hook that enforces permission tiers (read, work, ask-on-phone, never), credential files and system folders are off-limits, and the list of changed files comes from `git diff`, not from the model. Design choices are written up as decision records alongside a threat model.

`Python 3.12` `Starlette` `Tailscale` `ntfy` `pytest` · [docs](https://0hbrar0.github.io/tell-my-pc/) · [threat model](https://github.com/0HBrar0/tell-my-pc/blob/main/docs/threat-model.md)

### [clawdkin](https://github.com/0HBrar0/clawdkin) &nbsp;·&nbsp; <sub>JavaScript · v0.1.2</sub>

<p align="center"><a href="https://github.com/0HBrar0/clawdkin"><img src="assets/clawdkin.gif" width="260" alt="Clawdkin editing a file with a thought cloud above it, then holding up a sign to ask for permission, then celebrating."></a></p>

A small desktop companion that sits on the taskbar and shows what Claude Code is doing: it works while Claude works, hops and holds up a `!` when Claude needs approval, and gets up to mischief in between. Hover for a thought cloud with the current file or command, so a long task can run without watching the terminal.

Under the playfulness is a careful local pipeline: Claude Code hooks write small state files that an Electron app reads, nothing leaves the machine, and the hooks never block Claude, even when they fail. CI runs the tests on Windows, macOS and Linux.

`Electron` `Node.js` `Claude Code hooks` `GitHub Actions` · [watch the demo →](https://github.com/0HBrar0/clawdkin#readme)


### [world-line](https://github.com/0HBrar0/world-line) &nbsp;·&nbsp; <sub>TypeScript · live</sub>

<a href="https://0hbrar0.github.io/world-line/"><img src="assets/world-line.png" alt="World Line home page: the headline 'One text message to the past can rewrite history' over glowing branching lines." width="100%"></a>

An interactive, spoiler-safe explainer of the *Steins;Gate* time-travel story: a branching world-line map, animated mechanic walkthroughs, and a guided story mode. Every story fact comes from one validated data file and shows a confidence badge linking to its sources, and spoiler tiers keep later content out of the page entirely until you unlock it.

`React` `TypeScript` `Zod` `Framer Motion` `Vitest` `Playwright` · [open the site →](https://0hbrar0.github.io/world-line/)

<br>

## On the bench

Not public yet, so treat these as directions rather than results.

- **Audiolocate** — can a sound recording be placed on a map from acoustic evidence alone? Signal processing, physical models and reference data.
- **Bioverse** — an early concept for an explorable biological atlas with 3D anatomy and cited sources.

<br>

## Telemetry

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/telemetry-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/telemetry-light.svg">
  <img alt="Live telemetry for my public projects: number of projects, commits over the last 12 weeks, language mix, and weekly commit activity per project." src="assets/telemetry-dark.svg" width="100%">
</picture>

<sub>LATEST COMMITS</sub><br>
<!-- log:start -->
`2026-12-29` &nbsp; [clawdkin](https://github.com/0HBrar0/clawdkin) &nbsp; [Clawdkin 0.1.3: to-do dots, focus music with a boombox, coffee breaks](https://github.com/0HBrar0/clawdkin/commit/6be234d6fd6231c5191d097c981883aad3ab5d37)<br>
`2026-12-08` &nbsp; [SnowGlobe](https://github.com/0HBrar0/SnowGlobe) &nbsp; [README: Instagram link](https://github.com/0HBrar0/SnowGlobe/commit/e0038cef13b4fc282644d609cf9051f90ed37305)<br>
`2026-12-08` &nbsp; [SnowGlobe](https://github.com/0HBrar0/SnowGlobe) &nbsp; [Fuller globe shake, smooth frost scraping, scripted-cursor tests for snowballs and frost, city weather test](https://github.com/0HBrar0/SnowGlobe/commit/838a302b447ecd71f6d94734e468b76c75fbde74)<br>
`2026-12-08` &nbsp; [SnowGlobe](https://github.com/0HBrar0/SnowGlobe) &nbsp; [Feature fixes after desktop tests: globe swirl, smooth frost, taskbar snow under maximised windows, Santa target, rain, menu layout; README pictures](https://github.com/0HBrar0/SnowGlobe/commit/7ee32dfc087f9f4debddfce2bcf163b8e9785960)<br>
`2026-12-08` &nbsp; [SnowGlobe](https://github.com/0HBrar0/SnowGlobe) &nbsp; [Rendered sprites, folder icons, wallpapers](https://github.com/0HBrar0/SnowGlobe/commit/97c70a274f3195bb4c2f0bd1165fdda329d5bd33)<br>
`2026-12-08` &nbsp; [SnowGlobe](https://github.com/0HBrar0/SnowGlobe) &nbsp; [Softer drifts, faster settling, test batch script](https://github.com/0HBrar0/SnowGlobe/commit/c4cddb39b47c2b5993728a71811967703dd86eda)<br>
<!-- log:end -->

<sub>This section rebuilds itself every day: a [GitHub Action](.github/workflows/build.yml) runs a [small Python script](scripts/build.py) against the GitHub API and redraws the panel. No third-party widgets.</sub>

<br>

## Toolkit

**Use regularly** — Python · TypeScript / React · Git & GitHub Actions · Linux & the command line · Windows & PowerShell<br>
**Solid on the fundamentals** — Networking · SQL & databases · AWS · security fundamentals<br>
**Learning now** — Cloud infrastructure, DevOps & SRE · operating systems · AI agent tooling · algorithms

## Credentials

- **Humber Polytechnic** — Computer Systems Technician
- **AWS** Certified Cloud Practitioner
- **ISC2** Certified in Cybersecurity (CC)

<br>

<sub>Reach me here on GitHub: opening an issue on any repo is the best way.</sub>

<!--
  Contact links: add yours on the line above when ready, e.g.
  <a href="https://www.linkedin.com/in/YOUR-HANDLE/">LinkedIn</a>
-->
