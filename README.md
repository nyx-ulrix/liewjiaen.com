# liewjiaen.com

**Malcolm Liew Jia En's portfolio: projects on a 3D spiral, with a terminal for developers.**

[Live site](https://liewjiaen.com) · [Developer mode](https://liewjiaen.com/#dev) · [Visitor guide](documentation/USER_GUIDE.md) · [Architecture](documentation/ARCHITECTURE.md) · [Data and API](documentation/API.md) · [Decisions](documentation/DECISIONS.md) · [Troubleshooting](documentation/TROUBLESHOOTING.md)

![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white)
![CSS 3D](https://img.shields.io/badge/CSS_3D-663399?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-222222?logo=javascript&logoColor=F7DF1E)
![Node.js](https://img.shields.io/badge/Node.js-417E38?logo=nodedotjs&logoColor=white)
![GitHub Pages](https://img.shields.io/badge/GitHub_Pages-222222?logo=githubpages&logoColor=white)
![Cloudflare DNS](https://img.shields.io/badge/Cloudflare_DNS-F38020?logo=cloudflare&logoColor=white)

A list of projects doesn't show recruiters much. This site lets them scroll through each project, watch it running and read how it was built. Developers can explore the same content with shell commands. It is plain HTML, CSS and JavaScript with no framework or build step. A small dashboard on the owner's computer edits the content and publishes it.

![The Spiral view: project cards on a 3D spiral with the current project's name in the corner](documentation/media/spiral.webp)

## Contents

[Features](#features) · [Screens](#screens) · [Skills demonstrated](#skills-demonstrated) · [System diagram](#system-diagram) · [Data flow](#data-flow) · [Engineering trade-offs](#engineering-trade-offs) · [Tech stack](#tech-stack) · [Quickstart](#quickstart) · [Configuration](#configuration) · [Testing](#testing) · [Deployment](#deployment) · [Known limits](#known-limits) · [Project structure](#project-structure) · [Documentation](#documentation)

## Features

| Area | What it does |
| --- | --- |
| Spiral view | Turns a 3D spiral of project cards with the wheel, a swipe or the keyboard. The front card plays its video. |
| Project pages | Open out of their card with pictures, videos, bullet points, a write-up and links. |
| Developer mode | Works like a Linux terminal, with files, Tab completion, history and `grep` by skill. |
| About and contact | Shows the summary, experience, education, hackathons and leadership, and opens the visitor's own mail app. |
| Light and dark | Remembers a theme for each view. |
| Reduced motion | Skips animations for visitors whose system asks for less motion. |
| Dashboard | Edits projects and resume entries, resizes pictures and publishes with one button. It runs only on the owner's computer. |

## Screens

| Developer mode | Dashboard |
| --- | --- |
| ![Developer mode: a terminal with an ASCII-art name and suggested commands](documentation/media/developer-mode.webp) | ![The dashboard: project list, editing guide and publish button](documentation/media/dashboard.webp) |

## Skills demonstrated

| Skill | Where to see it |
| --- | --- |
| 3D interfaces without a library | `build()`, `tick()` and `draw()` in [`docs/app.js`](docs/app.js) place and turn the cards with CSS transforms |
| Interaction design | `nudge()` and `aim()` turn the wheel, swipes, keys, hover and focus into one smooth movement |
| Command-line design | The terminal in [`docs/app.js`](docs/app.js) has a virtual file system, command chaining and completion |
| Accessibility | Keyboard control, Esc to close and [reduced-motion styles](docs/style.css) |
| Securing a local server | [`server.js`](server.js) checks the host, a custom header, file names, paths and sizes, using no packages |
| Safe file handling | `server.js` writes each save to a temporary file, then renames it into place |
| Browser image processing | [`admin/admin.js`](admin/admin.js) makes WebP pictures, thumbnails and video posters before upload |

## System diagram

```mermaid
flowchart LR
  subgraph PC["Owner's computer (local only)"]
    ADM["Dashboard<br/>admin/"] -- "edits, uploads, publish" --> SRV["server.js<br/>127.0.0.1:7420"]
    SRV -- "writes" --> FILES[("docs/data.json<br/>docs/uploads/")]
  end
  SRV -- "git push" --> GH["GitHub repository"]
  GH -- "docs/ folder of main" --> PAGES["GitHub Pages"]
  CF["Cloudflare DNS<br/>liewjiaen.com"] -- "points to" --> PAGES
  V["Visitor's browser"] -- "looks up the domain" --> CF
  PAGES -- "HTML, CSS, JS, JSON, media" --> V
```

## Data flow

Every view is drawn from one content file:

```mermaid
flowchart LR
  EDIT["Edit in the dashboard"] --> DATA["docs/data.json"]
  DATA -- "publish" --> LIVE["Live site"]
  LIVE --> APP["app.js fetches data.json"]
  APP --> S["Spiral and titles"]
  APP --> P["Project popups"]
  APP --> A["About and contact"]
  APP --> T["Terminal files and grep"]
```

The [architecture guide](documentation/ARCHITECTURE.md) shows page loading, the spiral's movement, the popups, the terminal and publishing step by step.

## Engineering trade-offs

| Choice | Benefit | Cost |
| --- | --- | --- |
| [Static site with no build step](documentation/DECISIONS.md#adr-1-a-static-site-with-no-build-step) | No packages, builds or hosting bill | No type checking, and one large script |
| [One JSON content file](documentation/DECISIONS.md#adr-2-keep-all-content-in-one-json-file) | A project is added once and appears in every view | One syntax error stops the page |
| [Dashboard on the owner's computer](documentation/DECISIONS.md#adr-3-edit-through-a-dashboard-that-runs-only-on-the-owners-computer) | No public admin page to attack | Editing needs a computer with the repository |
| [CSS 3D instead of WebGL](documentation/DECISIONS.md#adr-4-draw-the-3d-view-with-css-transforms) | Cards stay normal, focusable page elements | No lighting or true depth sorting |
| [Media kept in git](documentation/DECISIONS.md#adr-7-resize-pictures-in-the-browser-and-keep-media-in-git) | No storage service | The repository keeps growing |

All eight are in the [decision records](documentation/DECISIONS.md).

## Tech stack

HTML · CSS 3D transforms · JavaScript modules · Node.js (standard library only) · GitHub Pages · Cloudflare DNS · Google Fonts

## Quickstart

You need [Node.js](https://nodejs.org) (LTS), [Git](https://git-scm.com) and a modern browser. There is nothing to install.

```bash
git clone https://github.com/nyx-ulrix/liewjiaen.com.git
cd liewjiaen.com
node server.js --no-open
```

Open `http://127.0.0.1:7420/` for the site or `http://127.0.0.1:7420/admin/` for the dashboard. On Windows you can double-click `Portfolio.cmd` instead.

To add or change a project, follow [Adding and editing entries](ADDING-ENTRIES.md).

## Configuration

There are no secrets or config files. Set the `PORT` environment variable to use another port. The name, links, colours and all other content are in `docs/data.json`. [Every field](documentation/API.md#content-file)

## Testing

There is no automated test suite. Changes are checked by hand against a short [checklist](documentation/DEVELOPMENT.md#check-a-change).

## Deployment

GitHub Pages serves the `docs/` folder of `main` and rebuilds about a minute after each push. The dashboard's Publish button commits and pushes that folder. [Hosting and domain setup](documentation/DEVELOPMENT.md#hosting-and-domain)

## Known limits

- Projects need JavaScript to appear.
- Pictures and videos are stored in git, so the repository gets larger over time.
- The dashboard has no password. It accepts connections only from the same computer.

[All known limits](documentation/ARCHITECTURE.md#known-limits)

## Project structure

```text
docs/                 The live site. Everything in this folder is public.
  index.html          Page shell; picks the view and theme before the first paint
  app.js              Spiral, titles, popups, contact and terminal
  style.css           Light and dark themes, layout
  data.json           All content: owner, projects, resume
  uploads/            Pictures and videos, each with a -t.webp thumbnail
  pixelpad/           Separate page and downloads for the PixelPad app
  CNAME, .nojekyll    GitHub Pages settings
admin/                Dashboard (never published)
server.js             Local server: saves, uploads and publishes
Portfolio.cmd         Starts the dashboard on Windows
documentation/        Guides, diagrams and screenshots
components/sphere/    The first landing page, kept for reference
graphify-out/         Generated map of the code
```

## Documentation

These guides are in `documentation/` because `docs/` is the live website.

| Document | What it covers |
| --- | --- |
| [Visitor guide](documentation/USER_GUIDE.md) | Spiral controls and every terminal command |
| [Adding and editing entries](ADDING-ENTRIES.md) | Changing content with the dashboard or by hand |
| [Architecture](documentation/ARCHITECTURE.md) | Diagrams, security, services and known limits |
| [Data and API reference](documentation/API.md) | The content file, media files and the dashboard's API |
| [Decision records](documentation/DECISIONS.md) | Why the main choices were made and what they cost |
| [Development guide](documentation/DEVELOPMENT.md) | Running, changing, checking and publishing the site |
| [Troubleshooting](documentation/TROUBLESHOOTING.md) | Fixes for the site, dashboard and publishing |
| [Handover](HANDOVER.md) | Current state, open items and things to watch |
| [Sphere view](components/sphere/README.md) | The archived first landing page |
| [Code map](graphify-out/GRAPH_REPORT.md) | Generated report on how the code connects |

## Credits

Typefaces: Host Grotesk, DM Mono and JetBrains Mono, served by Google Fonts.
