# Development guide

How to run, change, check and publish the site. To add or edit content, read [Adding and editing entries](../ADDING-ENTRIES.md) instead.

## Prerequisites

| Tool | What for |
| --- | --- |
| [Node.js](https://nodejs.org) (LTS) | Runs the local server. There are no packages to install. |
| [Git](https://git-scm.com) | Publishes changes |
| A modern browser | Runs the dashboard, which also resizes pictures |

The code map in `graphify-out/` is optional. Open `graphify-out/graph.html` in a browser to explore it, or read the [report](../graphify-out/GRAPH_REPORT.md).

## Run it

```bash
git clone https://github.com/nyx-ulrix/liewjiaen.com.git
cd liewjiaen.com
node server.js --no-open
```

Open `http://127.0.0.1:7420/` for the site or `http://127.0.0.1:7420/admin/` for the dashboard. On Windows, double-click `Portfolio.cmd` to start both.

| Option | What it does |
| --- | --- |
| `--no-open` | Doesn't open a browser |
| `PORT` environment variable | Uses another port. The default is 7420. |

If Windows has reserved the port, the server picks a free one and prints the address.

## Change the site

The site's code is three files in `docs/`: `index.html`, `app.js` and `style.css`. Edit one and refresh the page. Files are served with caching off, so there is nothing to rebuild.

**Everything in `docs/` is public.** That is why these guides are in `documentation/`.

| To change | Look in `docs/app.js` for |
| --- | --- |
| How the spiral turns | `nudge()`, `aim()`, `tick()` and `draw()` |
| The project popup | `launch()` and `openProject()` |
| Terminal commands | `manual` (the help text) and `cmds` (what each one does) |
| What Tab completes | `complete()` |

`docs/pixelpad/` is a separate page with its own files, built in another repository and copied here.

## Check a change

There is no automated test suite. Before you publish:

1. Open the site and scroll through the spiral with the wheel, a swipe and the arrow keys.
2. Open a project, look at its media, and close it with Esc.
3. Open **About me** and **Contact me**.
4. Open **Developer mode** and try `ls`, `cd projects`, `cat` and `grep`.
5. Repeat at phone width, in both themes, and with reduced motion turned on.
6. Check the browser console for errors.

To check `app.js` for syntax errors, copy it to a file ending in `.mjs` first, because it uses top-level `await`:

```bash
cp docs/app.js app-check.mjs
node --check app-check.mjs
rm app-check.mjs
```

## Publish

Press **Publish to GitHub Pages** in the dashboard, or push `main` yourself. GitHub Pages rebuilds in about a minute.

The dashboard publishes everything in `docs/`, including unfinished code changes there. It doesn't commit files outside `docs/`.

To see whether the build finished, using the GitHub CLI:

```bash
gh api repos/nyx-ulrix/liewjiaen.com/pages/builds/latest --jq .status
```

## Hosting and domain

GitHub Pages serves the `docs/` folder of `main`. Three things keep the domain working:

- `docs/CNAME` holds `liewjiaen.com`. Without it, the custom domain is dropped.
- `docs/.nojekyll` tells GitHub Pages to serve the files as they are.
- Cloudflare holds the DNS records, all set to **DNS only** so GitHub can issue the HTTPS certificate:

| Type | Name | Value |
| --- | --- | --- |
| A | `liewjiaen.com` | `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153` |
| CNAME | `www` | `nyx-ulrix.github.io` |

These are GitHub Pages' public addresses.
