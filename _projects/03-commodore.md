---
project-title: "Commodore"
project-type: "Build Scheduler Daemon - Rust"
project-status: "Active - Daily Use"
project-headline: "One build queue per machine for coding agents and CI. A daemon starts builds only when memory, pressure, and disk allow, and places each run on the host expected to finish it soonest."
# Percent of bytes, from `gh api repos/tjmisko/Commodore/languages` (2026-12-07)
languages:
  - { name: Rust, percent: 93.9, color: "#dea584" }
  - { name: TypeScript, percent: 3.6, color: "#7cc7e8" }
  - { name: Other, percent: 2.5, color: "#6e6e73" }
tags:
  - "all"
  - "software"
  - "tooling"
  - "automation"
arc:
  node:
    group: systems
    label: "Commodore"
    sub: "Schedule Builds Across Machines"
    span: "Nov 2026 – Present"
---
Commodore is one queue for builds on a build host. Its daemon is the only admission authority on the machine: agent runs and the GitHub Actions runner both submit through it, so builds take turns, urgent work goes first, and nothing starts until memory, pressure, and disk allow.

## Technical Details
* **Placement**: A broker surveys the fleet over ssh and picks the host with the lowest estimated wait, sync, compile, and run time, based on past receipts.
* **Presence**: A machine someone is working at can limit how much it builds while they are there.
* **Build Trees**: Jobs build in trees synced from the agent's worktree and cloned from a warm mirror of the main branch, so first builds compile only what differs.
