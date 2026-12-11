# Integration Examples

Minimal, dependency-light samples showing **how a POS / kiosk application talks to Winmore Digital edge AI services**. They focus on integration flow and best practices (event-driven triggers, callbacks, feedback loop), not on production UI.

| Example | Product | Language | What it shows |
| :--- | :--- | :--- | :--- |
| [idetector-python](./idetector-python/) | iDetector | Python 3 | Start/pause detection, notify barcode scans, listen for `MISS_SCAN` / `ERROR_SCAN` / `SHADOW_SCAN` alerts over WebSocket |
| [icanteen-node](./icanteen-node/) | iCanteen | Node.js | Subscribe to tray recognition results from the local WebSocket service with auto-reconnect |
| [iscale-csharp](./iscale-csharp/) | iScale | C# (.NET) | Event-driven "stable weight > 30 g" trigger logic and cashier feedback loop around the recognition engine |

## Before You Run

1. These samples require the corresponding **Winmore Digital local service / SDK installed and activated** on the device (evaluation licenses available).
2. Exact request/response fields, native function signatures and error codes are defined in the **official API manual shipped with the SDK**. Where this repository does not reproduce a field definition, the sample marks it with `TODO` or keeps parsing generic on purpose.
3. Request the evaluation package at [wmdigit.ai](https://wmdigit.ai) (Global) or [www.wmdigit.com](https://www.wmdigit.com) (China).

## License

Sample code in `examples/` is provided under the MIT License for integration reference. The Winmore Digital SDKs, services and models themselves are commercial software and are **not** included in this repository.
