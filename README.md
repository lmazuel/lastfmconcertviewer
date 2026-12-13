# Last.fm Event Scrapper

Scrape and visualize all events from a Last.fm user profile.

> [!IMPORTANT]
> Last.fm sign-in now requires a person to complete it in Firefox, including any Cloudflare challenge. Authenticated scraping can no longer run unattended, including in GitHub Actions. Rendering from an existing events file still works without sign-in.

## Setup

```bash
uv sync
```

To sign in while scraping, install Playwright's Firefox:

```bash
uv run playwright install firefox
```

Set your username in `.env`:

```dotenv
LASTFM_USERNAME=your_username
```

Run the scraper from a desktop session and enter your credentials in the Firefox window when prompted. The scraper no longer reads `LASTFM_PASSWORD` from `.env`. If `LASTFM_USERNAME` is unset, it skips sign-in, but Last.fm may return HTTP 406 for event detail pages.

## Usage

### All-in-one (scrape + render)

```bash
uv run python cli.py run "https://www.last.fm/user/mazman159/events"
```

This scrapes events to `mazman159_events.yaml`, downloads poster images to `images/`, and generates `index.html` in one step.

Options:
- `-o FILE` — Events output file (default: `<username>_events.yaml`). Poster images are saved to an `images/` folder next to this file.
- `--html FILE` — HTML output file (default: `index.html`)
- `--title NAME` — Page title (default: inferred from filename)
- `--no-posters` — Skip downloading poster images
- `--force-posters` — Re-download all poster images even if cached

### Scrape only

```bash
uv run python cli.py scrape "https://www.last.fm/user/mazman159/events" -o mazman159_events.yaml
```

Scrapes all events and downloads full-resolution poster images to an `images/` folder next to the output file.

Options:
- `-o FILE` — Output file (.yaml/.yml or .json). Without `-o`, outputs JSON to stdout (no images).
- `--no-posters` — Skip downloading poster images
- `--force-posters` — Re-download all poster images even if cached

### Render only

```bash
uv run python cli.py render mazman159_events.yaml -o index.html
```

Options:
- `-o FILE` — Output HTML file (default: `index.html`)
- `--title NAME` — Page title (default: inferred from filename)

Then open `index.html` in your browser. The `images/` folder must be alongside it for posters to display.

The standalone scripts `scrape.py` and `render.py` can still be used directly.

## Publishing to GitHub Pages

The nightly scrape workflow is disabled. To update [the site](https://concerts.mazman.net/), scrape and render locally, then push the generated `index.html` and its `images/` directory to `gh-pages`. Keep the branch's `CNAME` and `.nojekyll` files in place. GitHub Pages deploys the static files without running the scraper.

## Resume Copilot session

To continue working on this project with the same context, run:

```bash
copilot
```

Then type `/resume` to pick the previous session.

Session ID: ce67cdb4-02df-460e-8beb-ea76be99174d