# iCanteen — AI Food & Bakery Vision Checkout Integration Guide

**iCanteen** is Winmore Digital's edge AI visual checkout engine for smart cafeterias, corporate dining halls, and bakery chains. It recognizes multiple dishes or bakery items on a tray in a single frame and integrates into both modern and legacy POS terminals.

---

## Core Capabilities

- **Fast Multi-Item Tray Recognition**: Identifies multiple dishes or unwrapped bakery items simultaneously on one tray (typical recognition around 0.5s with high accuracy under standard lighting and training conditions; real-world performance depends on lighting, occlusion, and sample quality).
- **Single-Image Local Self-Learning**: Add new seasonal dishes or pastries in seconds directly at the terminal by taking a single photo and linking it to the menu item—no cloud retraining pipeline required.
- **Offline-Ready Edge Architecture**: Core inference runs locally so checkout stays operational during internet outages; optional cloud backup/restore keeps training data safe.
- **Dish & Plate Modes + Empty-Tray Detection**: Automatically detects tray arrival, captures, recognizes, and pushes line items to checkout.

---

## Integration Options for POS ISVs

| Platform | Interface | Best For |
| :--- | :--- | :--- |
| **Windows (Win 10, J6412+)** | Local HTTP / WebSocket (e.g. `ws://localhost:3000/api/ace-food/getProducts`) | Full POS UI integration with real-time item callbacks & feedback loop |
| **Windows (Legacy POS)** | **HID Driverless Mode** (keyboard / barcode scanner emulation) | Upgrading legacy POS terminals without modifying existing POS source code |
| **Android (Android 11, RK3568+)** | **AIDL Cross-Process SDK** (`WmSdk.bindService`, `importProducts`, `registerDetectionListener`) | Android smart POS terminals and all-in-one visual checkout kiosks |

---

## Core Software Workflow

1. **Activate & Calibrate**: Complete device activation, verify camera status, and crop the tray recognition ROI to exclude surrounding clutter.
2. **Sync Menu**: Import dish/bakery catalog via `syncProduct` / `importProducts`.
3. **Single-Image Training**: Place new items in the ROI on the local training UI, click the detected bounding box, bind the menu item, and save.
4. **Recognize & Feedback**: Receive multi-item recognition callbacks and submit cashier corrections (`setFeedBack`) for continuous local improvement.

---

## Request Evaluation SDK

Visit [wmdigit.ai](https://wmdigit.ai) (Global) or [www.wmdigit.com](https://www.wmdigit.com) (China) to request the iCanteen SDK, HID adapter guidance, or all-in-one hardware reference specifications.
