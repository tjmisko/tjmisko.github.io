---
project-title: "Limpid"
project-type: "Agent Response Reader - Rust, GTK & WebKit"
project-status: "Active - Daily Use"
project-headline: "A snappy, keyboard-driven reader for coding-agent responses, HTML artifacts, and markdown. Read a long answer as a clean page, comment on any block or answer the agent's questions <i>in situ</i>, and send responses back to the session on close."
github: limpid
# Percent of bytes, from `gh api repos/tjmisko/limpid/languages` (2026-12-07)
languages:
  - { name: Rust, percent: 92.9, color: "#dea584" }
  - { name: JavaScript, percent: 2.7, color: "#f1e05a" }
  - { name: HTML, percent: 2.0, color: "#e34c26" }
  - { name: Other, percent: 2.4, color: "#6e6e73" }
tags:
  - "all"
  - "software"
  - "tooling"
arc:
  node:
    group: agent-devtools
    label: "Limpid"
    sub: "Read and Answer Agent Responses"
    span: "Oct 2026 – Present"
---
Limpid is a lightweight Rust GUI to review agent turns, markdown files, and HTML. When coding agents produce multi-part responses with tables, codeblocks, math, and diagrams too unfriendly to read and comment on from your terminal, pop a limpid window with `/read`, navigate the page using your keyboard with vim-style modal editing, insert comments and answer questions `in situ`, edit agent-text directly, and submit your feedback to an agent automatically on `:wq`.

## Design Priorities
* **Fast**: A window should feel as quick as opening a file in the editor. With the host running, a new window opens in <100ms second, and cold starts are significantly faster than Chrome, Chromium, or Firefox on the same page.
* **Transparent to agents**: Agents write ordinary markdown. The questions convention is one line in an instruction file and reads normally in a terminal, so an agent that ignores it breaks nothing.
* **Read-only except comments**: Limpid never edits what the agent wrote. It stores only your replies, beside the page.
* **Keyboard-first**: Maintains the terminal-based workflow. Actions have keys, and vendored codemirror provides Vim-style text-editing inside comment blocks.

## Technical Details
<!--2026-12-07: Revise to bring up to date with the refactor that thinned out the GTK4/webkit host-->
* Rust workspace with three binaries. A small frontend command renders the page and hands it over a Unix socket to a long-running GTK4/WebKit host, which keeps one shared web process for all windows (so additional windows only need a few MiB of additional memory).
* Standard HTML is augmented with the basics needed for working effectively with agent responses:
  * Syntax highlighting uses treesitter grammars loaded at runtime, so that markdown codeblocks get proper syntax highlighting. 
  * LaTeX and Math renders as MathML.
  * Mermaid diagrams load after first paint and are cached.
* Every rendered block carries its byte range in the source, so comments, replies, and visual-mode yanks stay attached to the exact text they refer to.
* Thin plugins for Claude Code and pi bind a socket per agent session to send responses back to the calling session.

Limpid was built primarily by coding agents under my direction. Current support is Linux only.
