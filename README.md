# sps2026

Booth overview page of IPI (TTZ Sonthofen, Hochschule Kempten) for SPS 2026, published with GitHub Pages at https://ipi-hke.github.io/sps2026/.

- `index.html`: the page (single file, all media embedded).
- `slides/`: info slides (PDF) linked from the demo panels (`slides:` field in `DEMOS`).
- `.github/workflows/pages.yml`: deploys on every push to `SPS26` that touches these files.

Contacts are set per demo in `DEMOS` (`contact: [{n, mail}]`).

URL parameters: `?lang=en`, `?idle=45` (return to the automatic tour after 45 s without interaction; off by default on the web), `?dwell=12`, `?cursor=0`, `?align=center`, `?layout=top`.
