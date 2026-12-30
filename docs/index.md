---
description: >-
  Live HF band activity and solar conditions, updated every 3 hours from real
  observations: WSPR, RBN and PSK Reporter spots, solar flux and Kp index, with
  experimental model predictions for 6 global destinations.
---

# Ham Stats

**Live HF band activity and solar conditions, from real observations.**

Ham Stats provides live HF propagation intelligence for amateur radio operators.
The band, solar and source pages come from measured radio observations — WSPR beacons,
Reverse Beacon Network skimmers, PSK Reporter reception reports, and contest
QSOs — combined with real-time solar conditions from NOAA. The prediction tables
come from a model and are experimental.

- **Band Activity** — What's actually being heard across the HF spectrum
- **Solar Conditions** — Current SFI, Kp, and their impact on propagation
- **Historical Data** — Band-by-band trends, contest schedules, and DXpedition tracking
- **Predictions (experimental)** — What the IONIS model expects for six destinations

The predictions come from [IONIS](https://ionis-ai.com/), a physics-constrained neural network.
For technical details on the model and methodology, see
[ionis-ai.com](https://ionis-ai.com/).

![SFI](https://img.shields.io/badge/SFI_111-Moderate-2ea043?style=flat-square)
![Kp](https://img.shields.io/badge/Kp_4.0-Active-orange?style=flat-square)
![Conditions](https://img.shields.io/badge/Conditions-Unsettled_+_Radio_Blackout-orange?style=flat-square)

*Updated 15:02 UTC · NOAA SWPC*

---

## Model Predictions (Experimental)

!!! warning "Experimental predictions"

    These come from a model, IONIS V22-gamma, which **has not shown useful skill on independent data**: on
    8.4 million PSK Reporter paths it was never trained on, its correlation with the observed signal was +0.021
    (1 is perfect, 0 is no skill). For what is actually being heard, use the
    [band activity](/#band-activity-last-24-hours) table. A new model, V28, is in preparation and has not been
    trained yet. [Full results](https://github.com/IONIS-AI/ionis-training/issues/5).
??? info "How do these predictions work?"

    IONIS estimates the signal-to-noise ratio (SNR) for a given path — it has no concept
    of your station, antenna, power, or receiver.

    The model considers five things:

    - **Where** are the two grid squares? (distance, azimuth, latitude, midpoint)
    - **When** is it? (hour of day, season, day/night geometry)
    - **What frequency?**
    - **What's the sun doing?** (Solar Flux Index &rarr; MUF lift)
    - **What's the magnetosphere doing?** (Kp index &rarr; storm penalty)

    From these inputs, the model outputs a predicted SNR in dB. That value is then
    matched against the minimum decode thresholds for each mode — SSB needs a
    strong signal (+3 dB), while WSPR can pull signals out of the noise floor (-28 dB).

    The model was trained on about 38.7 million signature rows, which are summaries of
    WSPR, contest and DXpedition observations. They hold only signals that were heard, so
    the model learned how strong a path is when it is heard, not whether it is open.
    Station power and antennas are not model inputs, so your results will vary with yours.

*IONIS predictions from KI7MT (DN13) for the current solar conditions (SFI 111, Kp 4.0).*

| Destination | 10m | 12m | 15m | 17m | 20m | 30m | 40m | 60m | 80m | 160m |
|-------------|-----|-----|-----|-----|-----|-----|-----|-----|-----|-----|
| Europe (JN48) | CW | CW | CW | CW | CW | CW | CW | CW | FT8 | FT8 |
| Japan (PM95) | WSPR | WSPR | WSPR | WSPR | WSPR | — | WSPR | WSPR | WSPR | WSPR |
| S. America (GG87) | FT8 | FT8 | WSPR | WSPR | WSPR | WSPR | WSPR | WSPR | WSPR | WSPR |
| Africa (KG33) | WSPR | WSPR | WSPR | WSPR | WSPR | WSPR | WSPR | WSPR | WSPR | WSPR |
| Oceania (QF56) | FT8 | FT8 | FT8 | FT8 | FT8 | FT8 | WSPR | WSPR | WSPR | WSPR |
| Caribbean (FK68) | FT8 | FT8 | FT8 | WSPR | WSPR | WSPR | WSPR | WSPR | WSPR | WSPR |

*Mode thresholds: SSB &ge; +3 dB, RTTY &ge; -5 dB, CW &ge; -15 dB, FT8 &ge; -21 dB, WSPR &ge; -28 dB.
Predictions update every 3 hours with current solar conditions.*

---

## Band Activity (Last 24 Hours)

*Which bands had propagation in the last 24 hours, based on spots from all sources.
RBN archives lag ~24 hours; zeroes indicate no data in the window, not band closure.*

| Band | WSPR Spots | RBN Spots | PSKR Spots | Peak SNR | Status |
|------|-----------|-----------|------------|----------|--------|
| 10m | 35,313 | 0 | 0 | +43 dB | Open |
| 12m | 23,081 | 0 | 0 | +44 dB | Open |
| 15m | 107,934 | 0 | 0 | +45 dB | Strong |
| 17m | 108,958 | 0 | 0 | +45 dB | Strong |
| 20m | 576,242 | 0 | 0 | +44 dB | Strong |
| 30m | 260,336 | 0 | 0 | +44 dB | Strong |
| 40m | 568,686 | 0 | 0 | +44 dB | Strong |
| 80m | 138,731 | 0 | 0 | +43 dB | Strong |
| 160m | 29,753 | 0 | 0 | +41 dB | Open |

---

## Data Pipeline

| Source | Latest Date | Total Rows | Status |
|--------|------------|------------|--------|
| WSPR | 2026-09-22 | 12.68B | 98 days behind |
| RBN | 2026-09-21 | 2.38B | 98 days behind |
| PSK Reporter | 2026-09-22 | 7.13B | 99 days behind |
| Contest | Archive | 384.4M | Static |
| Solar | 2026-09-22 | 78,338 | 99 days behind |

---

## About This Site

Ham Stats is generated every 3 hours from a self-hosted ClickHouse database
containing **14+ billion** amateur radio propagation observations — one of the
largest curated datasets of its kind. No cloud services. No third-party APIs.
Every query runs against data we collected and maintain.

The data comes from four independent networks, each measuring a different layer
of HF propagation:

- **WSPR** (12.68B spots, 2008–present) — the SNR floor at minimum power
- **Reverse Beacon Network** (2.38B spots, 2009–present) — CW/RTTY measured signals
- **PSK Reporter** (7.13B spots, live since Feb 2026) — FT8/digital operational contacts
- **Contest Logs** (384.4M QSOs, 2005–present) — the SSB/RTTY ceiling at contest power

Solar indices (SFI, Kp, SSN) are joined at 3-hour resolution so every
propagation measurement has its solar context.

This site is a product of the [IONIS Project](https://github.com/IONIS-AI) —
the Ionospheric Neural Inference System.

*The logs were speaking for decades, but nobody was listening. Now we're
listening — and we're publishing what we hear.*