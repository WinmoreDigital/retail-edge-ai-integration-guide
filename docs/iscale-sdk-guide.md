# iScale — AI Retail Scale SDK Integration Guide

**iScale** is Winmore Digital's edge AI visual recognition solution for fresh produce, bulk snacks, and wet-market weighing scales. It runs locally on standard commercial scale/POS hardware so items placed on the scale are identified automatically without cashiers memorizing PLU codes.

---

## Core Capabilities

- **Offline Edge Inference (V3)**: Runs locally without requiring cloud round-trips; supports GPU acceleration when present and automatic CPU fallback.
- **Multi-Mode & Anti-Interference**: Supports Fresh/Snack mode (`modelId=0`) and Wet Market mode (`modelId=1`), regular/irregular polygon ROI cropping, empty-platter filtering, and background clutter masking.
- **Confidence-Based Candidate Filtering**: Dynamically narrows candidate lists based on similarity thresholds to simplify cashier UI.
- **Local Self-Learning & Auto-Correction**: Cashier confirmations and corrections feed back into the local feature database (supports up to 100,000-level local capacity).
- **LAN P2P Multi-Scale Sync**: Built-in lightweight TCP sync shares newly learned items incrementally across scales on the same store LAN (regular, master-only, or slave-only modes) without external servers.
- **Resilience**: Built-in SQLite health check and automatic backup/recovery during initialization.

---

## Typical Integration Lifecycle

### Windows (C-ABI DLL: `WmAceKG.dll`)
Compatible with C# (`DllImport`), C++, Python, and Delphi:

1. `Init()` — Initialize engine and run local database health check.
2. `InitPos(tenant, posCode, snNo)` — Bind and activate device.
3. Camera & ROI setup — Select camera and calibrate the weighing platter area (`SaveScaleSetting(x, y, width, height)` or built-in crop UI).
4. **Event-Driven Trigger (Important)**: Monitor scale weight; trigger `AutoDetect(productCodes, sessionId)` **once when weight increases by > 30g from zero and stabilizes** (avoid continuous idle polling).
5. **Feedback Loop**: After the cashier selects/confirms the item, call `SetFeedBack(code, sessionId, hit, productName)` to reinforce local accuracy.
6. Release resources cleanly on application exit.

### Android (Bound Service + `.jar` SDK)
`bindService` (`onCreate`) → `init` → `initPos` → `openCropPage` (first-time calibration) → `autoDetect` (on stable weight) → `setFeedback` (on cashier confirmation) → `unbindService` (`onDestroy`).

---

## Companion Tool: `wmpos-transfer`

For multi-scale store deployments, Winmore provides `wmpos-transfer` for centralized scale management:
- Cross-subnet IP scanning and scale status management
- Multi-source item import (MySQL, SQL Server, Oracle, plus `txt` / `Excel` / `CSV` files with scheduled monitoring)
- Batch item push, visual label template design, and 13/18-digit or custom barcode rule distribution

---

## Request Evaluation SDK

Visit [wmdigit.ai](https://wmdigit.ai) (Global) or [www.wmdigit.com](https://www.wmdigit.com) (China) to request the iScale evaluation package and full API documentation.
