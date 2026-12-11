# Winmore Digital — Retail Edge AI Integration Guide

Official technical overview and integration reference for **POS ISVs, electronic scale OEMs, self-checkout manufacturers, and retail/catering system integrators** evaluating Winmore Digital's edge AI vision SDKs and local services.

🌐 **Global Website**: [wmdigit.ai](https://wmdigit.ai) | 🇨🇳 **Chinese Website**: [www.wmdigit.com](https://www.wmdigit.com)

---

## Covered Edge AI Products

| Guide | Product | Core Use Case | Primary Interfaces |
| :--- | :--- | :--- | :--- |
| [iScale SDK Guide](./docs/iscale-sdk-guide.md) | **iScale** | AI weighing recognition for fresh produce, bulk snacks & wet markets | Windows C-ABI DLL / Service, Android Bound Service SDK, LAN P2P Sync |
| [iDetector Integration Guide](./docs/idetector-integration-guide.md) | **iDetector** | Real-time AI self-checkout loss prevention (missed scan, wrong/switched scan, obstruction) | Windows Local HTTP / WebSocket (`localhost:3001`), Android SDK, Standalone Pilot Mode |
| [iCanteen Integration Guide](./docs/icanteen-integration-guide.md) | **iCanteen** | Multi-item AI vision checkout for smart cafeterias & bakery chains | Windows HTTP / WebSocket / HID Driverless, Android AIDL SDK |

> Looking for **iHuman** (Windows CPU-only edge interactive digital human) or **EIS** (Smart Merchandising Assistant over ERP/POS)? Visit [wmdigit.ai](https://wmdigit.ai) or [www.wmdigit.com](https://www.wmdigit.com).

---

## Hardware & Platform Baseline Matrix

> Minimum reference configurations below are for initial technical screening. Final sizing depends on store workload, camera setup, and project requirements.

| Product | Platform | Minimum CPU | Memory | Storage | OS | Camera / Key Protocol |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **iScale** | Windows SDK / Service | Intel J1900 | 4 GB (2 GB ref min) | 64 GB | Windows 7+ (32/64-bit) | ≥720p@30fps USB camera; `WmAceKG.dll` (C-ABI) / LAN TCP sync |
| **iScale** | Android SDK / Service | RK3288 | 2 GB | 16 GB | Android 7.1+ | ≥720p@30fps camera; `.jar` + `WmService.apk` (`armeabi-v7a` / `arm64-v8a`) |
| **iDetector** | Windows Service | Intel J1900 | 4 GB | 64 GB | Windows 7+ (32/64-bit) | USB binocular RGB-D camera (no external power); HTTP / WebSocket |
| **iDetector** | Android Service / SDK | RK3288 | 2 GB | 16 GB | Android 7.1+ | USB binocular RGB-D camera; `WmLPService` SDK |
| **iCanteen** | Windows SDK / Service | Intel J6412 | 8 GB | 128 GB SSD | Windows 10 | Industrial USB camera; HTTP / WebSocket / HID driverless |
| **iCanteen** | Android Service / SDK | RK3568 (with NPU) | 4 GB | 16 GB | Android 11 | AIDL cross-process SDK (`WmSdk`) |

*Linux / embedded platform adaptations and deep ERP/CRM integrations are available on a project basis.*

---

## Recommended ISV Pilot Path

1. **Select 1 lab setup or 1 pilot store** with clean master data (PLU / SKU / barcode mapping).
2. **Validate hardware & camera framing** (lighting, ROI cropping, and depth/scale calibration).
3. **Run fast validation** (e.g., iDetector standalone no-integration mode, iCanteen HID mode, or iScale 50–200 SKU pilot).
4. **Integrate production callbacks** (recognition/alert events + cashier feedback loop) and verify offline operation.
5. **Scale across stores** using parameter templates (iDetector) or LAN P2P sync / `wmpos-transfer` (iScale).

---

## Request Evaluation SDK & Technical Support

SDK binaries, activation keys (evaluation licenses available), and full API reference manuals are provided directly to qualified ISVs, OEMs, and enterprise partners.

- **Global Partner & SDK Requests**: [https://wmdigit.ai](https://wmdigit.ai)
- **China Partner & Technical Support**: [https://www.wmdigit.com](https://www.wmdigit.com)
