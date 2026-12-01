# AuthBait V3

Landing page for **AuthBait V3** - the release-announcement site.

A single static page, no build step, no dependencies.

## What's in it

- `index.html` - the whole site (styles and script inline)
- `assets/showcase.mp4` - optional; drop your V3 showcase video here and it autoloads into the video frame

## Preview

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

## Deploy

GitHub Pages is wired up via `.github/workflows/pages.yml` - enable **Settings > Pages > Source: GitHub Actions** and push. The live site will appear at
`https://TessaroProtocol.github.io/authbait-v3/`.

## Customize

Everything lives in `index.html`:

- **Colors** - the `:root` CSS variables at the top (`--acc` is the accent green)
- **Price / features / CTA** - the `#pricing` section and the buttons in `.hero`
- **Support handle** - search for `CCCCCCCCCCCCCCCCCCCCCCCCCCCCC00` and replace with your real handle
- **Video** - replace `assets/showcase.mp4`; if the file is missing the page shows a placeholder instead of breaking

## Authorized use

AuthBait is a security-testing tool. Use it only on systems you own or have explicit written authorization to test. Unauthorized use is illegal in most jurisdictions.
