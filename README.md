# vibecode

Interactive analysis tools, each one a single self-contained HTML file.

**Live site:** https://agniel.github.io/vibecode/

## Tools

| Tool | File | What it does |
|---|---|---|
| Orbital Parameters | [`orbviz.html`](https://agniel.github.io/vibecode/orbviz.html) | Explore the six Keplerian elements in 3D: J2 precession, ECI/ECF frames and an animated ground track. |
| Cislunar Explorer | [`cislunar_explorer.html`](https://agniel.github.io/vibecode/cislunar_explorer.html) | The Earth–Moon system: Lagrange points, halo orbit families and low-energy transfers. |
| Oh Hell · Bid Calculator | [`ohhell.html`](https://agniel.github.io/vibecode/ohhell.html) | Monte Carlo bid solver under Vienna scoring with a hooked dealer, pricing each bid against the table mean. The default tab is Matt Glassman's version, where neural networks play out the simulated deals. The **Classic calculator** tab ([`ohhell-classic.html`](https://agniel.github.io/vibecode/ohhell-classic.html)) is the original, also with the Photo button. A third tab shows **Void odds**. The Photo button on the default tab reads your hand from a picture and sets trump from the leftmost card. |
| Playlist Analytics | [`playlists.html`](https://agniel.github.io/vibecode/playlists.html) | Spotify playlist dashboard with a play-through timeline, artist and track-length breakdowns, and mix-flow checks. Takes an Exportify CSV or a Spotify sign-in. |
| Oh Hell · Play the Bots | [`ohhell-play.html`](https://agniel.github.io/vibecode/ohhell-play.html) | Full games against 3–5 bots, with hand review and per-card mistake reports. By Matt Glassman, built on the calculator's engine. |
| Oh Hell · Scoring | [Home games](https://oh-hell-family.pages.dev/) · [Vienna Oh Hell Club](https://oh-hell-bcy.pages.dev/) (password) | Matt Glassman's scorekeepers for live games, hosted on Cloudflare Pages. The landing page links to them; they aren't part of this repo. |
| My 2026 · On the Globe | [`timeline-2026.mp4`](https://agniel.github.io/vibecode/timeline-2026.mp4) | A 30-second video of a year's flights and drives on a 3D Earth. |

`index.html` is the landing page that links them all.

## How it's built

- **One file per tool.** Plain HTML, CSS and JavaScript, with no framework, bundler or build step. What the browser loads is the full source.
- **Hosted on GitHub Pages** from `main`. Merging a change publishes it within a minute or two.
- **Few outside dependencies.** Google Fonts. The Void odds tab loads Plotly from jsDelivr the first time it's opened.

### Running locally

Open any `.html` file directly, or serve the folder so that features needing a real web address work:

```sh
python3 -m http.server 8000   # then visit http://localhost:8000/
```

Two features only work on the live site:

- **Spotify sign-in** in Playlist Analytics needs its redirect address registered with Spotify.
- **The Photo button** in the bid calculator goes through a relay that only accepts requests from `agniel.github.io`.

## Other files

| Path | Purpose |
|---|---|
| `worker/` | Cloudflare Worker that relays hand photos to Claude for the Photo button. It holds the Anthropic API key and enforces a group password and a daily cap. The deploy steps are in [`worker/README.md`](worker/README.md). |
| `void_odds.py` | Computes the exact probabilities behind the Void odds tab: how likely it is that j of N players hold k voids, for 3–7 players. Needs NumPy. Run `python3 void_odds.py` to write `void_odds.json` and `void_odds.csv`; it checks its results as it runs. |
| `oh-hell-void-odds.xlsx` | The void-odds tables as a spreadsheet. |
| `ohhell-sample*.jpg` | Sample table photo and the crop of the hand, shown on the calculator's first load. The read was done ahead of time, so loading the page makes no API call. |
| `*.old` | Earlier versions of the landing page and calculator, kept for reference. |

## License

[GNU GPL v3](LICENSE). Forks and modified versions must stay open source under the same license.
