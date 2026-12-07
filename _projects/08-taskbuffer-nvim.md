---
project-title: "Taskbuffer"
project-type: "Neovim Plugin - Lua, with a TypeScript Obsidian Port"
project-status: "Completed April 2026"
project-headline: "Centralizes plaintext tasks distributed through markdown notes and codebases into one time-sorted interactive Neovim buffer (or Obsidian window, for mobile support)."
github: taskbuffer.nvim
tags:
  - "all"
  - "software"
  - "tooling"
arc:
  lane: software
  row: 6
  start: 2024.5
  end: 2025
  kind: cli
  era: 1
  label: "Taskbuffer"
  sub: "Bash CLI + Go date filter · hand-written"
  span: "Oct 2024 – Jun 2025"
  phases:
    - start: 2024.75
      end: 2025.5
      span: "Oct 2024 – Jun 2025"
      note: "Bash CLI and Go filter to collect, sort, and group tasks into date horizons."
    - start: 2026.13
      end: 2027
      span: "Feb 2026 – Present"
      note: "Neovim Go plugin and its Lua rewrite. Replacement of the Go binary was gated on Lua reproducing Go's output byte-for-byte; the TypeScript port for Obsidian is held in parity the same way."
  node:
    small: true
    order: 3
    kind: cli
    era: 2
    label: "Taskbuffer"
    sub: "Neovim + Obsidian plugins · Lua, TypeScript · agent-directed"
    span: "Feb 2026 – Present"
---
Taskbuffer collects tasks from my notes and projects into one Neovim buffer, sorted and grouped into horizons. Edits in the central virtual buffer modify the source notes in place. Task state remains distributed, making it easy to create and group tasks locally for projects or in code.

Today, Taskbuffer in Neovim is pure Lua with a ripgrep dependency. I use it daily as my primary task management interface.

## History
* Taskbuffer began as a Bash script in 2024, with a small Go program taking over date bucketing when the vault grew.
* I converted and extended this to a Go-based Neovim plugin in early 2026, but this required a clunky `go build` step on the user's machine, so I had agents rebuild it in pure Lua.
* A TypeScript port for Obsidian implements the same core behavior, held in parity by a written contract and a ported test corpus. It enables me to work from the taskbuffer on my phone.

I hand-wrote the early versions, then used coding agents to port and extend functionality to taskbuffer.nvim and obsidian-taskbuffer.
