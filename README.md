# ideas- — Fortnite Sprite Checklist

A GitHub Pages checklist of the fortnite.gg sprite tracker list: tick **Owned** / **Mastered** per sprite; marks save automatically in the browser.

## Live site

- Primary custom domain: **https://moonlightlounge.life/**
- Fallback GitHub Pages URL: **https://jezza202.github.io/ideas-/**

The custom domain requires the DNS A records below at the domain registrar (One.com):

| Type | Host | Value |
| --- | --- | --- |
| A | `@` / `moonlightlounge.life` | `185.199.108.153` |
| A | `@` / `moonlightlounge.life` | `185.199.109.153` |
| A | `@` / `moonlightlounge.life` | `185.199.110.153` |
| A | `@` / `moonlightlounge.life` | `185.199.111.153` |
| CNAME | `www` | `Jezza202.github.io` |

GitHub Pages has issued and approved the HTTPS certificate for `moonlightlounge.life` and `www.moonlightlounge.life`; **Enforce HTTPS** is enabled. HTTP and `www` requests redirect to `https://moonlightlounge.life/`.

## Files

- `index.html` — the whole app (HTML + CSS + JS inline; no build step).
- `.nojekyll` — serves the file as-is, skipping Jekyll.

## How it works

- ⭐ **Owned** and ★ **Mastered** ticks persist in `localStorage` (key `fortnite-sprite-checklist-v1`) per browser — no account required for local use.
- **Export backup** downloads a JSON file; **Import backup** restores marks on another device.
- **GitHub Gist sync** (optional): a classic GitHub token with only the `gist` scope creates a secret gist of the marks; Upload/Download carry ticks between phone and PC. It does not connect to Epic Games or read Fortnite ownership.
- Cards are grouped into labeled season sections with per-season owned/mastered counts. Filters: search, sprite group, variant, rarity, season, All / Owned / Mastered / Missing views, and name A–Z sort. **Own all** marks every sprite as Owned; **Master all** marks every sprite as Owned and Mastered; **Max season** marks the selected season only.
- Sprite thumbnails load from `fortnite.gg`; the checklist works offline once loaded.

## Updating the list

Edit the `const DATA = [...]` array near the top of the `<script>` block in `index.html`. Fields: `id`, `n` name, `p` parent group, `v` variant, `r` rarity, `s` season, `c` V-Buck cost, `img` icon URL.
