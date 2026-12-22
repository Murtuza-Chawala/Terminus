<div align="center">

# Terminus

**The interactive Linux command workspace.**

Find a command, understand its syntax, build pipelines visually, and practice in a browser-based sandbox.

[**Open live app →**](https://murtuza-chawala.github.io/Terminus/) · [Features](#features) · [Architecture](#architecture) · [Run locally](#run-locally)

`React 19` · `TypeScript` · `Vite` · `Tailwind CSS`

</div>

## Why Terminus?

Linux commands are powerful, but finding the right flags, combining tools, and learning unfamiliar syntax can interrupt a developer's workflow. Terminus brings reference material and practice into one interface.

## Features

| Capability | What you can do |
|---|---|
| **Command browser** | Search and explore categorized command cards |
| **Interactive manuals** | Read syntax, flags and practical examples |
| **Visual pipeline builder** | Compose commands from source, filter, transform and output blocks |
| **Terminal simulator** | Practice supported commands on a simulated filesystem and system state |
| **Personal workspace** | Save favorites and custom commands locally |
| **Theme switcher** | Choose default, retro or synthwave styling |
| **Optional AI integration** | The Gemini service can generate structured command details when configured |

> The simulator is educational and is not an actual Linux shell. Generated commands and manual content should be reviewed before running them on a real machine.

## Architecture

```mermaid
flowchart TD
    A[React workspace] --> B[Command catalog]
    A --> C[Visual builder]
    A --> D[Command modal]
    C --> D
    D --> E[Terminal simulator]
    A --> F[Local storage]
    D -. optional .-> G[Gemini service]
```

| Module | Responsibility |
|---|---|
| [App.tsx](App.tsx) | Navigation, search, themes and workspace state |
| [constants.ts](constants.ts) | Built-in command catalog |
| [components/VisualBuilder.tsx](components/VisualBuilder.tsx) | Command pipeline composition |
| [components/TerminalSandbox.tsx](components/TerminalSandbox.tsx) | Simulated terminal environment |
| [services/geminiService.ts](services/geminiService.ts) | Optional structured AI-generated command details |

## Run locally

Use a recent Node.js release and npm.

```bash
git clone https://github.com/Murtuza-Chawala/Terminus.git
cd Terminus
npm install
npm run dev
```

To produce a static build:

```bash
npm run build
npm run preview
```

GitHub Pages serves a compiled build from the `gh-pages` branch. Use `npm run build -- --base=./` when rebuilding the static deployment, without any API key in the browser bundle.

The built-in command reference and simulator do not require a private API key. The existing optional Gemini integration reads a locally configured environment variable at build time.

**Security note:** Do not embed a personal Gemini API key in a public frontend build. A production deployment should route model requests through an authenticated backend rather than expose credentials in browser JavaScript.

## Explore

Command categories include file management, text processing, networking, system information, permissions, processes, archives, disk usage and shortcut cheat sheets.

---

Created by **Murtuza Chawala** · [More developer projects](https://github.com/Murtuza-Chawala?tab=repositories)
