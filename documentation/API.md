# Data and local API reference

The public site has no API: it reads one static file. The dashboard has a small API that exists only on the owner's computer.

- [Content file](#content-file)
- [Media files](#media-files)
- [Dashboard API](#dashboard-api)
- [Links into the site](#links-into-the-site)

## Content file

`docs/data.json` has three keys.

### `site`

| Field | What it holds |
| --- | --- |
| `name`, `location` | The owner's name and place |
| `role` | The line above the name. The dashboard calls it **Headline**. |
| `summary` | The About me paragraph |
| `links` | One `Label \| URL` per line. The email, GitHub and LinkedIn links also fill **Contact me**. |
| `accent`, `accent2` | The two accent colours |
| `banner` | ASCII-art name for Developer mode |

### `projects`

A list of up to 50, in display order.

| Field | What it holds |
| --- | --- |
| `title`, `tagline` | The name and one-line description |
| `year`, `type` | Such as `2026` and `Hackathon` |
| `tools` | Comma-separated. `grep` in Developer mode searches them. |
| `text` | Bullet points, one per line |
| `writeup` | Paragraphs separated by a blank line. Optional. |
| `links` | One `Label \| URL` per line |
| `images` | File names in `docs/uploads/`. The first is the cover. |

### `resume`

A list of sections, each with a `name` and `items`. An item has a `title`, `org`, `when` and `text` (one bullet per line). The first word of a section's name becomes its file name in Developer mode.

[Example project and hand-editing steps](../ADDING-ENTRIES.md#by-hand-editing-datajson)

## Media files

Each entry in `images` needs two files in `docs/uploads/`:

| File | Example | Size |
| --- | --- | --- |
| Picture or video | `budgeter.webp`, `demo.mp4` | Up to 1600 px, or up to 50 MB for a video |
| Thumbnail or poster | `budgeter-t.webp`, `demo-t.webp` | 480 px |

## Dashboard API

`server.js` listens on `http://127.0.0.1:7420`. Every `/api/` call needs the header `X-GM: 1`, and every request needs a `localhost` or `127.0.0.1` host. Otherwise the answer is `403`.

| Method | Path | Body | Result |
| --- | --- | --- | --- |
| PUT | `/api/data` | The whole `data.json`, up to 5 MB | `200 saved`, or `400` for more than 50 projects or invalid JSON |
| POST | `/api/upload?name=<file>` | The file's bytes, up to 50 MB | `200 uploaded` |
| DELETE | `/api/upload?name=<file>` | None | `200 deleted`, also when the file doesn't exist |
| POST | `/api/publish` | None | Streams Git's output as plain text while it commits and pushes `docs/` |

File names may contain letters, digits, `_` and `-`, and must end in `.webp`, `.jpg`, `.mp4` or `.webm`. Any other API call returns `404`.

`/api/publish` always answers `200`, because it starts sending output before Git finishes. The last line says whether the push worked.

### Pages it serves

| Path | What it returns |
| --- | --- |
| `/` | The site, from `docs/` |
| `/admin/` | The dashboard |
| `/guide.md` | `ADDING-ENTRIES.md`, shown as the dashboard's how-to |
| `/live` | A redirect to the live site |

## Links into the site

A link ending in `#dev`, such as `https://liewjiaen.com/#dev`, opens Developer mode.
