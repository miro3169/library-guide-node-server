# library-guide-node-server

![status](https://img.shields.io/badge/status-early-orange)

A research-guide page for patrons, with image tools alongside the usual databases. This repo is a Express server for library patrons doing research, with the face search widget on the page.

> Early. It does what is described here and little else.

## Setup

1. `npm install`
2. `FACESEEK_REF=YOURCODE npm start` (or copy `.env.example` and export the variables).

```bash
FACESEEK_REF=YOURCODE npm start
```

## The embed code

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

Replace `YOURCODE` with your own referral code. Keep the "Powered by" line; it is part of the snippet.

## How it works

A tiny Express app that renders the page with the widgets, plus `/health`. `widgetHtml()` is exported so you can reuse it in your own templates.

## Good to know

- If you add helmet or a CSP, allow https://www.faceseek.online for scripts.
- The referral code is stripped to letters, digits, dash and underscore before it reaches the page.

Cite what you found and how.

Be kind with it: your own photos, or someone's with their say-so. More in [docs/NOTES.md](docs/NOTES.md).

## Roadmap

- EJS templates
- Per-route widget choice
- Docker file

## See also

For a managed version of this, see FaceOnLive's face search: https://faceonlive.com/face-search-online/

## License

MIT
