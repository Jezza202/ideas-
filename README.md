# ideas- — Fortnite Sprite Checklist

A GitHub Pages checklist of the fortnite.gg sprite tracker list: tick **Owned** / **Mastered** per sprite; marks save automatically in the browser.

## Live site

Once Pages is enabled (Settings → Pages → **Deploy from a branch** → `main` / `(root)`):

**https://jezza202.github.io/ideas-/**

## Files

- `index.html` — the whole app (HTML + CSS + JS inline; no build step).
- `.nojekyll` — serves the file as-is, skipping Jekyll.

## How it works

- ⭐ **Owned** and ★ **Mastered** ticks persist in `localStorage` (key `fortnite-sprite-checklist-v1`) per browser — no account required for local use.
- **Export backup** downloads a JSON file; **Import backup** restores marks on another device.
- **GitHub Gist sync** (optional): a classic GitHub token with only the `gist` scope creates a secret gist of the marks; Upload/Download carry ticks between phone and PC. It does not connect to Epic Games or read Fortnite ownership.
- Filters: search, sprite group, variant, rarity, All / Owned / Mastered / Missing views, name A–Z sort.
- Sprite thumbnails load from `fortnite.gg`; the checklist works offline once loaded.

## Updating the list

Edit the `const DATA = [...]` array near the top of the `<script>` block in `index.html`. Fields: `id`, `n` name, `p` parent group, `v` variant, `r` rarity, `s` season, `c` V-Buck cost, `img` icon URL.
