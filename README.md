# minimal-index

A zero-dependency, minimalist launcher homepage.

## Features

- **Floating squircle launcher grid** with ambient mesh + film-grain backdrop (dark/light toggle)
- **Pinned quick-access bar** (defaults to `LinksHub`; toggle any tile's pinned state in settings)
- **Mirror switcher**: click the `+N` badge or right-click any tile to open/promote alternate domains
- **In-browser editor**: add, edit, reorder, delete links, pick icons, and export/import JSON backups (`localStorage`)
- **Custom background rotator**: paste image URLs or upload local images (stored locally in IndexedDB), random shuffle on load, adjustable blur and dim overlay
- **Keyboard navigation**: `/` search, `Enter` open, arrow keys move across the grid, `Esc` close/clear
- **PWA ready**: installable via `manifest.json` + offline-capable network-first service worker (`sw.js`)

## Keeping the Repo Private (Optional)

GitHub Pages requires a public repo on free plans. To keep your link list private:

1. Switch the GitHub repository to **Private** (Settings → General → Danger Zone).
2. In **Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git**, select the private repo with no build command and output directory `/`.
3. Optionally enable **Cloudflare Access** (Zero Trust → Access → Applications) in front of the Pages URL for email/PIN login.
