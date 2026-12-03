<p align="center"><img src="logo.png" alt="Squirrel's pixel-art squirrel logo" width="96"></p>

<h1 align="center">Squirrel</h1>

<p align="center">Screenshots, stashed. A tiny screenshot tool for Windows and the open-source server that hosts its links.</p>

<p align="center"><img src="showcase.gif" alt="Squirrel capturing part of a chart with Ctrl+Shift+S, then the link unfurling into a preview in a chat" width="720"></p>

Press **Ctrl+Shift+S**, drag over what you want to share, and it's on your clipboard. Turn on uploading and you get a link instead, which unfurls into the screenshot itself wherever you paste it.

We build Squirrel in the open: a native app that stays out of your way, and a server anyone can run. There are no accounts and no API keys. Uploads are cleaned of hidden metadata, and whoever uploads a screenshot can delete it at any time.

## What we make

| Repository | What it is |
|---|---|
| [**squirrel**](https://github.com/SquirrelScreenshot/squirrel) | The Windows app: a 3 MB tray app written in Rust. Captures at your screen's real resolution and uploads over HTTPS. |
| [**squirrel-server**](https://github.com/SquirrelScreenshot/squirrel-server) | The image host behind the links. Run it publicly or privately with one Docker command. |
| [**docs**](https://github.com/SquirrelScreenshot/docs) | [docs.sqrl.abdullahcxd.org](https://docs.sqrl.abdullahcxd.org): installing, settings, self-hosting and the API. |
| [**website**](https://github.com/SquirrelScreenshot/website) | The project website, served from a Cloudflare Worker, plus the source of the video above. |

## Get it

See [squirrel.abdullahcxd.org](https://squirrel.abdullahcxd.org), or download the installer from the [latest release](https://github.com/SquirrelScreenshot/squirrel/releases/latest). It installs without admin rights. To keep your screenshots on your own domain, [run your own server](https://github.com/SquirrelScreenshot/squirrel-server#run-it) and point the app at it.

Everything here is MIT licensed. Issues and pull requests are welcome, and so are questions and ideas on [Discord](https://discord.gg/N5qhJW4G9T).
