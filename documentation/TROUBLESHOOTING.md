# Troubleshooting

## The live site

**It still shows the old version.** Wait about a minute after publishing, then press Ctrl+F5. Link previews in chat apps are cached separately and can take a day to update.

**The page loads but shows no projects.** `docs/data.json` is probably not valid JSON. The browser console names the position of the error. Check the file with:

```bash
node -e "JSON.parse(require('fs').readFileSync('docs/data.json','utf8')); console.log('valid')"
```

**A project has a blank card.** Its picture or thumbnail is missing. Each picture or video in `images` needs a second file with `-t` in its name, such as `budgeter.webp` and `budgeter-t.webp`.

**The domain stopped working.** Check that `docs/CNAME` still contains `liewjiaen.com`, and that the Cloudflare records match the [list](DEVELOPMENT.md#hosting-and-domain).

**The HTTPS certificate expired or never arrived.** Set the Cloudflare records to **DNS only** (grey cloud). GitHub can't renew the certificate through Cloudflare's proxy.

## The dashboard

**`Portfolio.cmd` says Node.js is missing.** Install the LTS version from [nodejs.org](https://nodejs.org) and run it again.

**The top bar says NOT SAVED.** The server window was closed. Start `Portfolio.cmd` again and redo the last change.

**It opens on a different port.** Windows sometimes reserves port 7420, so the server uses a free one. The console window shows the address.

**The console says "Already running".** The dashboard is open in another window, or another program is using port 7420. Close that program, or set the `PORT` environment variable.

**"Forbidden" or "Forbidden host".** Open the dashboard at `127.0.0.1` or `localhost`, not another name. A script that calls the API must send the header `X-GM: 1`.

**An upload fails.** Files can be up to 50 MB. Use MP4 or WebM for videos.

**Publish fails.** Read the last lines in the dashboard's console. Usually Git needs you to sign in again: run `git push` once in a terminal. If the remote has newer commits, run `git pull --rebase` first.

## Development

**`node --check docs/app.js` reports an error about `await`.** Copy the file to one ending in `.mjs` and check that instead. [Steps](DEVELOPMENT.md#check-a-change)

**The site looks like the phone version.** The window is narrow. Widen it to see the desktop layout.
