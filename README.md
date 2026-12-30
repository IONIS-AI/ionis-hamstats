# ionis-hamstats

**Source for [ham-stats.com](https://ham-stats.com)** — HF propagation reports generated from real data.

## What Is This?

A static site built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) that publishes HF band conditions, solar impact analysis, and propagation reports. The band, solar and source figures come from measured amateur radio observations. The prediction tables come from a model and are experimental (see below).

The site is generated every 3 hours from observations collected from four independent networks (raw rows, 19 December 2026):

| Source | Volume | What It Measures |
|--------|--------|-----------------|
| **WSPR** | 13.3B spots (2008–present) | SNR floor at minimum power (~200 mW) |
| **Reverse Beacon Network** | 2.39B spots (2009–present) | CW/RTTY measured signals |
| **PSK Reporter** | 10.2B rows (Feb 2026+) | FT8/digital operational contacts |
| **Contest Logs** | 398M QSOs (2005–present) | SSB/RTTY ceiling at contest power |

Solar indices (SFI, Kp, SSN) are joined at 3-hour resolution so every measurement has its solar context.

## Publish Pipeline

The site is fully automated via `publish.py` — a Jinja2 template engine that renders markdown and pushes to GitHub, where Actions deploys via `mkdocs gh-deploy`. `refresh.py` first copies the aggregated results from ClickHouse into a PostgreSQL serving layer, so publishing doesn't re-read the raw data.

```
ClickHouse
    ↓
refresh.py + queries/*.sql (24 SQL files; hourly, daily and weekly groups)
    ↓
PostgreSQL serving layer
    ↓
publish.py → Jinja2 render
    ↓
templates/**/*.md.j2 (20 templates)
    ↓
docs/*.md (generated output)
    ↓
git push → GH Actions → mkdocs gh-deploy → ham-stats.com
```

**CLI usage:**

```bash
python publish.py              # render only (preview)
python publish.py --push       # render + commit + push
python publish.py --build      # render + mkdocs build (local preview)
python publish.py --dry-run    # list what would change
python publish.py --from-clickhouse --host <clickhouse-host>   # skip the serving layer
```

**Schedule:** systemd timers in [`systemd/`](systemd/) publish every 3 hours and refresh the serving layer hourly, daily and weekly.

## IONIS V22-gamma Predictions

> **Experimental.** V22-gamma does not generalise to independent data: on 8,366,893 PSK Reporter paths it was never trained
> on, its correlation with the observed SNR is +0.021 (+0.459 on a split of its own training sources). Treat its predictions as
> experimental. The next model, V28-Spectre, has not been trained yet. Details:
> [ionis-training](https://github.com/IONIS-AI/ionis-training).

The homepage includes a live prediction table from the IONIS V22-gamma model with PhysicsOverrideLayer (IonisGate, 205K params). For each publish cycle, the model predicts SNR from KI7MT (DN13) to six representative contest destinations across six bands, using the current SFI and Kp from `wspr.live_conditions`.

Predicted SNR is classified into the best decodable mode:

| Mode | SNR Threshold |
|------|--------------|
| SSB | >= +3 dB |
| RTTY | >= -5 dB |
| CW | >= -15 dB |
| FT8 | >= -21 dB |
| WSPR | >= -28 dB |
| Closed | < -28 dB |

The model loads from [ionis-validate](https://github.com/IONIS-AI/ionis-validate) and runs on CPU.

## Project Structure

```
ionis-hamstats/
├── refresh.py              # ClickHouse aggregates → PostgreSQL serving layer
├── publish.py              # Main script: render → push
├── requirements.txt        # mkdocs-material, clickhouse-connect, Jinja2
├── mkdocs.yml              # MkDocs Material configuration
├── queries/                # SQL files (24), one per logical query
│   ├── solar_current.sql
│   ├── bronze_status.sql
│   ├── band_activity_24h.sql
│   ├── sfi_trend_7d.sql
│   ├── kp_trend_7d.sql
│   └── ...
├── templates/              # Jinja2 source templates (20)
│   ├── index.md.j2
│   ├── bands/
│   │   ├── index.md.j2
│   │   └── band.md.j2     # Rendered 9x (one per HF band)
│   ├── solar/
│   ├── sources/
│   ├── dataset/
│   └── contests/
└── docs/                   # Generated output (committed, deployed)
    ├── about.md            # Static — never overwritten
    ├── methodology/        # Static — never overwritten
    └── (everything else generated from templates/)
```

## Site Sections

| Section | Content |
|---------|---------|
| **Home** | Color-coded SFI/Kp badges, data pipeline status, band activity, IONIS predictions |
| **Bands** | Per-band propagation reports (160m–10m) with spot volume, SNR, and solar context |
| **Solar** | Current conditions, 7-day trends, storm impact analysis, solar cycle tracking |
| **Sources** | Per-source statistics (WSPR, RBN, PSKR, Contest) with band/mode breakdowns |
| **Dataset** | Total row counts, growth tracking, geographic coverage |
| **Contests** | Weekend recaps with spot volume spikes and band breakdowns |
| **Methodology** | How raw spots become signatures, data quality filtering |

## Building Locally

```bash
python -m venv --system-site-packages .venv
.venv/bin/pip install -r requirements.txt
.venv/bin/python publish.py --build
mkdocs serve
```

Open `http://localhost:8000` to preview. Requires ClickHouse access for live data.

## Part of the IONIS Project

Ham Stats is a product of [IONIS-AI](https://github.com/IONIS-AI) — the Ionospheric Neural Inference System. The model and data documentation live at [ionis-docs](https://github.com/IONIS-AI/ionis-docs).

## License

GPL-3.0 — see [LICENSE](LICENSE).
