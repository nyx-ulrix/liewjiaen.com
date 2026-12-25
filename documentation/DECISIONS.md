# Architecture decision records

The decisions that shape the code, with what each one costs. They were written up on 24 December 2026 from the code and commit history. Dates are when each change landed.

| # | Decision | Status |
| --- | --- | --- |
| [1](#adr-1-a-static-site-with-no-build-step) | A static site with no build step | Accepted |
| [2](#adr-2-keep-all-content-in-one-json-file) | Keep all content in one JSON file | Accepted |
| [3](#adr-3-edit-through-a-dashboard-that-runs-only-on-the-owners-computer) | Edit through a dashboard that runs only on the owner's computer | Accepted |
| [4](#adr-4-draw-the-3d-view-with-css-transforms) | Draw the 3D view with CSS transforms | Accepted |
| [5](#adr-5-replace-the-sphere-with-a-spiral) | Replace the sphere with a spiral | Accepted |
| [6](#adr-6-make-developer-mode-a-linux-style-shell) | Make Developer mode a Linux-style shell | Accepted |
| [7](#adr-7-resize-pictures-in-the-browser-and-keep-media-in-git) | Resize pictures in the browser and keep media in git | Accepted |
| [8](#adr-8-revert-the-retro-restyle) | Revert the retro restyle | Reverted |

## ADR 1: A static site with no build step

**24 September 2026**

- **Context.** The site shows projects and a resume. It has no accounts and stores nothing about visitors.
- **Decision.** Write plain HTML, CSS and one JavaScript module, and let GitHub Pages serve the `docs/` folder as it is.
- **Trade-off.** There are no packages to update, no build to fail and no server to pay for. In return, there is no type checking or bundling, and all the site's behaviour sits in one file of about 700 lines.

## ADR 2: Keep all content in one JSON file

**24 September 2026**

- **Context.** The spiral, title list, popups, About panel and terminal all show the same projects.
- **Decision.** Keep the owner's details, projects and resume in `docs/data.json`. Every view draws itself from that file.
- **Trade-off.** A project is added once and appears everywhere, with no code change. In return, the site can't show anything until the file loads, and one syntax error stops the whole page.

## ADR 3: Edit through a dashboard that runs only on the owner's computer

**24 September 2026**

- **Context.** Editing JSON and resizing pictures by hand is slow, but an online admin page would need sign-in and a backend.
- **Decision.** Run a small Node.js server with no packages on `127.0.0.1`. It serves the dashboard, saves edits and publishes with `git push`. It checks the `Host` header and needs a custom header on API calls. Each save is written to a temporary file and then renamed over the real one.
- **Trade-off.** There is no public admin page to attack, and a crash can't leave a half-written file. In return, editing only works on a computer with the repository and Git access.

## ADR 4: Draw the 3D view with CSS transforms

**24 September 2026**

- **Context.** The cards are ordinary pictures, videos and links that need to be clicked and focused.
- **Decision.** Place HTML elements in space with CSS 3D transforms, with no WebGL and no 3D library. In the spiral, each frame moves only the wrapper, not every card.
- **Trade-off.** Cards stay normal page elements, and nothing extra is downloaded. In return, there is no lighting or true depth sorting, and very large numbers of cards would be harder to draw smoothly.

## ADR 5: Replace the sphere with a spiral

**7 October 2026, replaces the sphere from 24 September 2026**

- **Context.** The first landing page put the cards on a sphere that visitors dragged. A sphere has no first or last card, so it doesn't show the projects in order.
- **Decision.** Put the cards on a spiral that turns as the visitor scrolls. The old view is kept in `components/sphere/` and isn't published.
- **Trade-off.** Projects now have a clear order, from the newest down, and the normal scroll gesture moves through them. In return, a visitor sees only a few cards at once, so a title list and counter show where they are.

## ADR 6: Make Developer mode a Linux-style shell

**8 October 2026**

- **Context.** Developer mode began as a terminal with its own commands.
- **Decision.** Give it a small virtual file system and familiar commands such as `ls`, `cd`, `cat` and `grep`, with Tab completion and history. Names of files and projects also work on their own.
- **Trade-off.** Visitors who know a shell can use it straight away, and suggestions help those who don't. In return, it is a second interface to keep in step with the first, and it copies only a small part of a real shell.

## ADR 7: Resize pictures in the browser and keep media in git

**24 September 2026**

- **Context.** The site needs small, fast pictures, and the server has no packages for image work.
- **Decision.** The dashboard uses the browser to turn each picture into a WebP of up to 1600 px and a 480 px thumbnail, and to take a poster frame from each video. The files are committed with the content.
- **Trade-off.** No image library or storage service is needed, and the repository is a full copy of the site. In return, the repository keeps every old picture, and videos are uploaded as they are, so the owner must keep them short.

## ADR 8: Revert the retro restyle

**Merged 30 October 2026, reverted 31 October 2026**

- **Context.** A retro operating-system look was built on a branch and merged.
- **Decision.** Revert it a day later and return to the earlier design.
- **Trade-off.** The site keeps one consistent style. The experiment stays in the git history (`7c7704d`) if it is wanted again.
