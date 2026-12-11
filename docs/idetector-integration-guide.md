# iDetector — AI Self-Checkout Loss Prevention Integration Guide

**iDetector** adds a lightweight edge AI loss-prevention layer directly onto existing self-checkout (SCO) kiosks—using a single USB binocular RGB-D depth camera and a local service, without requiring full-store ceiling sensors or shelf-scale retrofits.

---

## What iDetector Detects in Real Time

- **Missed Scans (Scan Avoidance)**: Items passing through the scan/bagging zone without a valid barcode scan.
- **Wrong / Switched Barcodes**: Scanning a low-value barcode while passing a different item.
- **Obstructions / Fake Scans**: Covering the camera or simulating a scan motion without scanning.
- **Produce Mis-Selection & Unattended Exceptions**: Real-time alerts before payment, plus visual evidence capture for store review.

> *Note: iDetector is designed to help reduce self-checkout shrinkage through real-time detection, pre-payment intervention, and visual audit trails. Actual detection performance depends on store lighting, camera mounting/calibration, SKU catalog quality, and threshold tuning; a 1–2 week pilot is recommended to establish store-specific baselines.*

---

## Two Deployment Modes

1. **Standalone (No-Integration) Pilot Mode**: Runs alongside the existing POS without code changes—ideal for a rapid 1–2 week store pilot to verify detection effectiveness and re-scan rates.
2. **POS-Integrated Mode**: The POS software controls detection lifecycle and handles customer/attendant UI prompts directly (disable standalone mode once integrated).

---

## Key Integration Interfaces

### Windows Local Service (`WmLossPreventService` on `localhost:3001`)
- `GET /api/lossPrevent/start` — Enable detection when entering the checkout/cart screen
- `GET /api/lossPrevent/pause` — Pause detection when leaving the checkout screen
- `POST /api/lossPrevent/autoDetect` — Notify service upon barcode scan (`barcode`, `plu`, `shoppingCartItemId`)
- `WS /api/lossPrevent/getScanResult` — Receive real-time callbacks (`MISS_SCAN`, `ERROR_SCAN`, `SHADOW_SCAN`, and attendant confirmation events)
- `GET /api/lossPrevent/openSettingPage` — Open configuration UI (minimize to tray during production operation so detection stays active)

### Android SDK (`WmLPService`)
`bindService` → `init` → `start` (cart `onResume`) → `autoDetect` (on barcode scan) → `pause` (cart `onPause`) → `unbindService` (`onStop`).

---

## Hardware & Calibration Highlights

- **Camera**: USB binocular RGB-D depth camera (no external power adapter required), typically mounted 900–1200 mm above the scan zone.
- **Two-Zone Calibration**: Separate the **Image Recognition Zone** (hand detection, extended ~15 cm around the scan area) from the **Motion Detection Zone** (strictly aligned with the active scan area).
- **Template Rollout**: Export tuned parameter templates from the first calibrated kiosk and apply them across identical kiosk models during multi-store rollouts.

---

## Request Evaluation Package

Visit [wmdigit.ai](https://wmdigit.ai) (Global) or [www.wmdigit.com](https://www.wmdigit.com) (China) for camera specifications, evaluation licenses, and full POS integration manuals.
