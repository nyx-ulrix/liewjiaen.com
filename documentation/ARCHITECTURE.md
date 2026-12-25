# Architecture

How the site and its local dashboard are put together. The reasons behind the main choices are in the [decision records](DECISIONS.md).

- [System overview](#system-overview)
- [Inside the site](#inside-the-site)
- [Loading the page](#loading-the-page)
- [Turning the spiral](#turning-the-spiral)
- [Opening a project](#opening-a-project)
- [Developer mode commands](#developer-mode-commands)
- [Editing and publishing](#editing-and-publishing)
- [Security](#security)
- [Services](#services)
- [Known limits](#known-limits)

## System overview

There are two parts. Visitors get static files from GitHub Pages. The owner edits those files with a dashboard that runs only on their own computer.

```mermaid
flowchart LR
  subgraph PC["Owner's computer (local only)"]
    CMD["Portfolio.cmd"] --> SRV["server.js<br/>Node, 127.0.0.1:7420"]
    SRV -- "serves" --> ADM["admin/<br/>dashboard"]
    ADM -- "PUT /api/data, POST /api/upload" --> SRV
    SRV -- "writes" --> FILES[("docs/data.json<br/>docs/uploads/")]
    ADM -- "POST /api/publish" --> SRV
  end
  SRV -- "git add docs, commit, push" --> GH["GitHub<br/>nyx-ulrix/liewjiaen.com"]
  GH -- "builds docs/ from main" --> PAGES["GitHub Pages"]
  CF["Cloudflare DNS<br/>liewjiaen.com"] -- "A + CNAME records" --> PAGES
  V["Visitor's browser"] -- "https://liewjiaen.com" --> CF
  PAGES -- "index.html, app.js, style.css,<br/>data.json, uploads/" --> V
  GF["Google Fonts"] -- "Host Grotesk, DM Mono,<br/>JetBrains Mono" --> V
```

## Inside the site

`docs/index.html` loads one stylesheet and one module, and everything is drawn from `docs/data.json`:

```mermaid
flowchart TB
  IDX["index.html<br/>picks the view and theme before first paint"] --> APP["app.js"]
  IDX --> CSS["style.css<br/>light and dark tokens"]
  APP -- "fetch" --> DATA["data.json<br/>site, projects, resume"]
  APP --> SPIRAL["Spiral view<br/>build, tick, draw"]
  APP --> TITLES["Title list, counter and arrow"]
  APP --> POPUP["Project popup<br/>media grid and viewer"]
  APP --> ABOUT["About me drawer"]
  APP --> CONTACT["Contact overlay"]
  APP --> TERM["Developer mode terminal<br/>virtual file system and commands"]
```

Behaviour worth knowing before you change it:

- **View and theme.** A short script in `index.html` picks both before the first paint, so the page doesn't flash. The last view and each view's theme are kept in `localStorage`.
- **Media.** Cards use the 480 px thumbnails. Only the front card plays its video.
- **Reduced motion.** When the visitor's system asks for less motion, the entrance, typing and popup animations are skipped.
- **Untrusted text.** Content is HTML-escaped before it is drawn, and links are limited to `http(s)` and `mailto`.

## Loading the page

```mermaid
flowchart TD
  A["Visitor opens liewjiaen.com"] --> B{"Last view saved in this browser,<br/>or a link ending in dev?"}
  B -- "Developer mode" --> C["Terminal, with its saved theme<br/>(dark the first time)"]
  B -- "Spiral view" --> D["Spiral, with its saved theme<br/>(light the first time)"]
  C --> E["app.js fetches data.json"]
  D --> E
  E --> F["Fill About me, the title list and the terminal's boot lines"]
  F --> G["build(): place every card on the helix"]
  G --> H["Every frame, tick() eases the spiral<br/>from six cards back into place"]
```

## Turning the spiral

Cards sit on a helix: card *i* is turned `i × 40°` around the vertical axis, pushed out to the radius and dropped a little, so nine cards make a turn and turns never overlap. Each frame only the wrapper moves (`preserve-3d` inside a `perspective` stage).

```mermaid
flowchart TD
  W["Mouse wheel or swipe<br/>(up, right or diagonal)"] --> N["nudge(): move the goal by part of a card"]
  N --> S["After 140 ms of stillness,<br/>settle the goal on a whole card"]
  K["Arrow or Page keys"] --> AIM["aim(i): goal = card i"]
  T["Hover or Tab onto a card or name"] --> AIM
  S --> L["tick(): position eases toward the goal"]
  AIM --> L
  L --> Q{"Did it move?"}
  Q -- "no" --> L
  Q -- "yes" --> D["draw(): turn and raise the wrapper, dim cards by depth,<br/>play the front card's video, slide and fade the three titles,<br/>update the counter and shorten the arrow"]
  D --> L
```

## Opening a project

```mermaid
flowchart TD
  C["Click a card or a project name"] --> L["launch(i)"]
  L --> A["aim(i): turn its card to the front"]
  A --> W{"Card in front<br/>(or 900 ms passed)?"}
  W --> O["openProject(i): media grid, details,<br/>write-up and links"]
  O --> F["The popup grows out of the card"]
  F --> X["Closes on Esc, the x, a click outside,<br/>or resting on another card for 350 ms"]
  X --> R["The card returns to the spiral"]
```

## Developer mode commands

The terminal has a small Linux-style file system and a handful of familiar commands.

```mermaid
flowchart LR
  H["~ = /home/visitor"] --> PR["projects/<br/>one .md per project"]
  H --> FILES["about.txt, contact.txt, skills.txt,<br/>experience.txt, education.txt,<br/>hackathons.txt, leadership.txt"]
```

```mermaid
flowchart TD
  I["Enter, a clicked link, or Tab to complete"] --> R["run(): echo the prompt, keep history,<br/>split chained commands"]
  R --> E["exec() each part"]
  E --> Q{"Is the first word a command?"}
  Q -- "yes" --> CMD["ls, cd, pwd, cat, tree, grep, whoami, mail,<br/>history, echo, date, uname, man, clear, exit"]
  Q -- "no" --> F{"Is it a file, a folder<br/>or a project name?"}
  F -- "file or project" --> SHOW["Show it, as cat would"]
  F -- "folder" --> CD["Go into it, as cd would"]
  F -- "neither" --> NF["command not found"]
  CMD --> P["print(): each block types itself in,<br/>without scrolling the view"]
  SHOW --> P
  NF --> P
```

## Editing and publishing

```mermaid
sequenceDiagram
  actor You
  participant D as Dashboard (browser)
  participant S as server.js
  participant G as GitHub
  participant P as GitHub Pages
  You->>D: Edit a field or drop pictures
  D->>S: PUT /api/data (400 ms after the last keystroke)
  S->>S: Write data.json.tmp, then rename it over data.json
  D->>S: POST /api/upload (WebP up to 1600 px and a 480 px thumbnail)
  You->>D: Publish to GitHub Pages
  D->>S: POST /api/publish
  S->>G: git add docs, commit "Update portfolio", push
  G->>P: Build docs/ from main (about a minute)
  P-->>You: Live at liewjiaen.com
```

## Security

The public site has no backend, accounts or forms, so there is nothing to sign in to. The dashboard can change files and push to GitHub, so `server.js` protects it in four ways:

| Guard | What it stops |
| --- | --- |
| Listens on `127.0.0.1` only | Other devices on the network |
| Checks the `Host` header | Websites that point their own domain at the local address (DNS rebinding) |
| Needs an `X-GM` header on every API call | Requests from other websites, which can't send it without permission |
| Checks file names, paths and sizes | Writing outside `docs/uploads/`, reading outside the served folders, and oversized uploads |

The server has no password. Any program already running on the same computer could call it.

## Services

| Service | What it does here |
| --- | --- |
| GitHub | Holds the code and all content. The dashboard's Publish button pushes here. |
| GitHub Pages | Serves the `docs/` folder of `main` at `liewjiaen.com` over HTTPS and rebuilds after each push. |
| Cloudflare | Holds the domain and its DNS records. [The records](DEVELOPMENT.md#hosting-and-domain) |
| Google Fonts | Serves Host Grotesk (Spiral view), DM Mono (years) and JetBrains Mono (terminal, where SF Mono isn't installed). |

There is no database, build step, analytics or paid hosting. **Contact me** is a `mailto:` link, so visitors write from their own mail app.

## Known limits

- **It needs JavaScript.** Projects are drawn from `data.json` in the browser, so a visitor or crawler without JavaScript sees no projects.
- **One bad character stops the site.** `data.json` must stay valid JSON. The dashboard always writes valid JSON, but hand edits can break it.
- **Media lives in git.** `docs/uploads/` is about 64 MB and the history grows with each new picture or release file.
- **The dashboard stops at 50 projects** and 50 MB per file.
- **There are no automated tests.** Changes are checked by hand with the [checklist](DEVELOPMENT.md#check-a-change).
