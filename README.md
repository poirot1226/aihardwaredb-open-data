# Consumer AI Hardware 2-Year True Ownership Cost Dataset (v1.2.0)

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Canonical Source](https://img.shields.io/badge/Canonical-aihardwaredb.com%2Fdata%2F-0ea5e9)](https://aihardwaredb.com/data/)

> **Canonical Live Dataset, Interactive Table & Monthly Updates:** [https://aihardwaredb.com/data/](https://aihardwaredb.com/data/)  
> **All 38 Audited Devices by Category:** [https://aihardwaredb.com/devices/](https://aihardwaredb.com/devices/)  
> **2026 Consumer AI Hardware Cost Index:** [https://aihardwaredb.com/reports/ai-hardware-cost-index/](https://aihardwaredb.com/reports/ai-hardware-cost-index/)  
> **Interactive 6–36 Month TCO Calculator:** [https://aihardwaredb.com/tools/true-cost-calculator/](https://aihardwaredb.com/tools/true-cost-calculator/)  
> **AI Hardware Shutdown Graveyard:** [https://aihardwaredb.com/graveyard/](https://aihardwaredb.com/graveyard/)  
> **Formula & Methodology:** [https://aihardwaredb.com/methodology/#cost-formula](https://aihardwaredb.com/methodology/#cost-formula)

## Overview

This repository mirrors the open, document-verified **AIHardwareDB v1.2.0 dataset** covering **38 personal consumer AI wearables** across AI voice recorders, wearable pendants, smart rings, AI glasses, AI translation & recording earbuds, companion robots, and discontinued/bricked wearables (explicitly excluding desktop GPU boxes or cloud compute servers) — **12 deep-audited models** with full standalone review pages + **26 spec-indexed models**.

Every active device is measured against one reproducible ownership formula:

```text
24-Month True Cost = Verified Retail Hardware Price (USD) + (24 × Monthly Equivalent Subscription Tier)
```

Discontinued and cloud-shutdown devices (such as **Humane AI Pin**, **Limitless Pendant**, and **Even Realities G1**) are explicitly tagged with `status: service_shutdown` or `status: discontinued`, have `null` for active 24-month cost fields, and preserve their historical cost separately in `documented_cost_historical_usd` so automated pipelines never mistake bricked hardware for buyable devices.

## Files Included

| File | Format | Canonical Live URL |
|---|---|---|
| [`v1/hardware.csv`](./v1/hardware.csv) | CSV (38 rows, 33 fields) | `https://aihardwaredb.com/data/v1/hardware.csv` |
| [`v1/hardware.json`](./v1/hardware.json) | Structured JSON (38 devices) | `https://aihardwaredb.com/data/v1/hardware.json` |
| [`v1/schema.json`](./v1/schema.json) | JSON Schema (Draft 2020-12) | `https://aihardwaredb.com/data/v1/schema.json` |
| [`v1/price-changelog.json`](./v1/price-changelog.json) | 30-Day Official Store Audit Log | `https://aihardwaredb.com/data/#price-changelog` |

## Highlighted Deep-Audited Devices (12 Standalone Reviews · Verified 2026-12-21)

| Device | Category | Hardware MSRP | 24-Mo Min | 24-Mo Annual Pro | 24-Mo Max/Unlimited | Local Storage | Deep Audit |
|---|---|---:|---:|---:|---:|---|---|
| **Plaud Note** | Voice Recorder | $159 | $159 | $359 | $639 | 64GB flash | [Audit](https://aihardwaredb.com/devices/plaud-note/) |
| **Plaud Note Pro** | Voice Recorder | $179 | $179 | $379 | $659 | 64GB flash | [Audit](https://aihardwaredb.com/devices/plaud-note-pro/) |
| **Plaud NotePin** | Voice Recorder | $159 | $159 | $359 | $639 | 64GB flash | [Audit](https://aihardwaredb.com/devices/plaud-notepin/) |
| **Pocket AI (HeyPocket)** | Voice Recorder | $129 | $129 | $609 | $849 | 64GB flash | [Audit](https://aihardwaredb.com/devices/pocket-ai-recorder/) |
| **Omi (Based Hardware)** | Voice Pendant | $129 | $129 | $129 (BYOK) | $669 | BLE + BYOK/open firmware | [Audit](https://aihardwaredb.com/devices/omi-pendant/) |
| **Anker Soundcore Work** | Voice Recorder | $159 | $159 | $359 | $359 | 8GB flash | [Audit](https://aihardwaredb.com/devices/anker-soundcore-work/) |
| **SwitchBot AI MindClip** | Voice Recorder | $120 | $120 | $320 | $600 | 64GB flash + OpenAPI CLI | [Audit](https://aihardwaredb.com/devices/switchbot-ai-mindclip/) |
| **Mobvoi TicNote** | Voice Recorder | $160 | $160 | $328 | $520 | 64GB flash (600 free min/mo) | [Audit](https://aihardwaredb.com/devices/mobvoi-ticnote/) |
| **RingConn Gen 2** | Smart Ring | $299 | $299 | $299 | $299 | Biometric buffer ($0/mo) | [Audit](https://aihardwaredb.com/devices/ringconn-gen-2/) |
| **Oura Ring 4** | Smart Ring | $349 | $493 | $493 | $493 | Biometric buffer ($5.99/mo req.) | [Audit](https://aihardwaredb.com/devices/oura-ring-4/) |
| **Timekettle W4 Pro** | AI Earbuds | $449 | $449 | $449 | $449 | Interpreter ($0/mo) | [Audit](https://aihardwaredb.com/devices/timekettle-w4-pro/) |
| **Viaim RecDot** | AI Earbuds | $229 | $229 | $389 | $549 | Onboard case flash (600 free min/mo) | [Audit](https://aihardwaredb.com/devices/viaim-recdot/) |

### Key Category Hubs & Comparisons
- [AI Voice Recorders Hub](https://aihardwaredb.com/category/ai-voice-recorders/) · [Plaud Note vs. Pocket AI](https://aihardwaredb.com/compare/plaud-note-vs-pocket-ai-recorder/) · [TicNote vs. Plaud Note](https://aihardwaredb.com/compare/mobvoi-ticnote-vs-plaud-note/)
- [AI Smart Rings Hub](https://aihardwaredb.com/category/ai-smart-rings/) · [RingConn Gen 2 vs. Oura Ring 4](https://aihardwaredb.com/compare/ringconn-gen-2-vs-oura-ring-4/) · [Ultrahuman Ring AIR vs. Oura Ring 4](https://aihardwaredb.com/compare/ultrahuman-ring-air-vs-oura-ring-4/)
- [AI Translation & Recording Earbuds Hub](https://aihardwaredb.com/category/ai-earbuds/) · [Zero-Subscription AI Hardware Filter](https://aihardwaredb.com/filters/no-subscription/)
- [DIY $25–$35 ESP32-S3 Zero-Subscription AI Voice Recorder BOM](https://aihardwaredb.com/guides/diy-zero-subscription-ai-voice-recorder-bom/)

## Key Fields (`v1/schema.json`)

- `status`: `active` | `discontinued` | `service_shutdown`
- `coverage_level`: `deep_audit` (live full review page) | `indexed_spec` (master index row)
- `two_year_total_min_usd` / `two_year_total_annual_pro_usd` / `two_year_total_unlimited_usd` (`null` for inactive devices)
- `documented_cost_historical_usd` (populated for discontinued / bricked hardware only)
- `has_recording_led`, `has_camera`, `local_storage`, `export_formats`, `byok_api_support`, `open_source_firmware`, `openness_score_out_of_5`
- `price_verified_at`, `plans_updated_at` & `official_source_url`

## Permanent DOIs

- **Zenodo (CERN):** [10.5281/zenodo.24460062](https://doi.org/10.5281/zenodo.24460062)
- **Figshare:** [10.6084/m9.figshare.35100805](https://doi.org/10.6084/m9.figshare.35100805)

## How to Cite (CC BY 4.0)

**APA / Editorial:**
```text
AIHardwareDB. (2026). Consumer AI Hardware 2-Year True Cost Dataset (Version 1.2.0) [Data set]. Verified 2026-12-21. https://aihardwaredb.com/data/
```

**BibTeX:**
```bibtex
@dataset{aihardwaredb_2026_v1_2,
  author    = {{AIHardwareDB}},
  title     = {2026 Consumer AI Hardware 2-Year True Cost Dataset},
  year      = {2026},
  version   = {1.2.0},
  note      = {38 devices, 33 fields; verified 2026-12-21; CC BY 4.0},
  url       = {https://aihardwaredb.com/data/}
}
```

## Corrections & Contact

Spotted a pricing or subscription tier update? Open an issue here, use our [$0 Free Device / Correction Form](https://aihardwaredb.com/submit/), or email `contact@aihardwaredb.com` with the official vendor documentation URL.
