<!-- faceonlive-brand:start -->
<p align="center">
  <a href="https://faceonlive.com/"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/faceonlive-banner.svg" alt="FaceOnLive" width="288" height="100"></a>
</p>

<p align="center">
<a href="https://solutions.faceonlive.si/docs"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/buttons/docs.svg" alt="Read the docs" width="137" height="28"></a>&nbsp;
<a href="https://huggingface.co/FaceOnLive"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/buttons/demos.svg" alt="Try live demos" width="142" height="28"></a>&nbsp;
<a href="https://faceonlive.com/contacts/"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/buttons/evaluation.svg" alt="Request evaluation" width="152" height="28"></a>
<br>
<a href="https://faceonlive.com/" title="FaceOnLive website"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/faceonlive.svg" alt="FaceOnLive website" width="24" height="24"></a>&ensp;
<a href="mailto:contact@faceonlive.com" title="Email FaceOnLive"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/email.svg" alt="Email FaceOnLive" width="24" height="24"></a>&ensp;
<a href="https://www.linkedin.com/company/faceonlive-sdk/" title="FaceOnLive on LinkedIn"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/linkedin.svg" alt="FaceOnLive on LinkedIn" width="24" height="24"></a>&ensp;
<a href="https://x.com/face_on_live" title="FaceOnLive on X"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/x.svg" alt="FaceOnLive on X" width="24" height="24"></a>&ensp;
<a href="https://huggingface.co/FaceOnLive" title="FaceOnLive on Hugging Face"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/icons/huggingface.svg" alt="FaceOnLive on Hugging Face" width="24" height="24"></a>
<br>
<a href="https://solutions.faceonlive.si/"><img src="https://raw.githubusercontent.com/FaceOnLive/.github/main/profile/assets/agent-solutions-badge.png" alt="Agent Solutions" width="168" height="23" align="absmiddle"></a>&nbsp;
Self-hosted identity checks for AI agents via MCP and REST.
</p>

<p align="center"><sub><b>On-premise face liveness detection (face anti-spoofing) server for Windows. Passive, single-image presentation attack detection for photos, screen replays and masks. REST API. FaceOnLive.</b></sub></p>

> Part of the [FaceOnLive](https://faceonlive.com) on-premises identity verification suite · [solutions.faceonlive.si](https://solutions.faceonlive.si) · [Face-Liveness-Detection-SDK-Windows on GitHub](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows)
<!-- faceonlive-brand:end -->

# FaceOnLive Face Liveness Detection SDK for Windows — Passive Anti-Spoofing, On-Premise REST API

<!-- faceonlive-overview:start -->
<p align="center">
<img src="https://img.shields.io/badge/platform-Windows-7A5BC4?style=flat-square&logo=windows&logoColor=white" alt="badge">
<img src="https://img.shields.io/badge/runs-100%25_offline-2A1E3D?style=flat-square" alt="badge">
<img src="https://img.shields.io/badge/liveness-passive-C0541A?style=flat-square" alt="badge">
<img src="https://img.shields.io/badge/by-FaceOnLive-EC8A3A?style=flat-square" alt="badge">
</p>

On-premise **face liveness detection (face anti-spoofing) server for Windows**. Send one image and get a Real / Spoof verdict with a score. It detects printed photos, screen replays and masks, and runs fully offline.

| | |
| --- | --- |
| **Platform** | Windows |
| **Integration** | REST API · Python |
| **Deployment** | On-premise server — your hardware, your network |
| **Website** | [faceonlive.com](https://faceonlive.com) · [solutions.faceonlive.si](https://solutions.faceonlive.si) |

### Highlights

- **Passive liveness detection** — a single RGB image, no user interaction
- **Presentation-attack detection** — printed photo, screen replay and mask spoofs
- **Private by design** — offline, no cloud calls; images stay on your server
- **Production licensing** — license keys bound to your machine code

### Use cases

eKYC and customer onboarding · access control and face attendance · visitor and workforce check-in · fraud prevention · presentation-attack detection.
<!-- faceonlive-overview:end -->

## Features

| Feature | API |
| ------- | --- |
| **Passive face liveness** — score one RGB image for presentation attacks | `POST /api/v1/liveness/detect` · `sdk.liveness` |
| Printed photo, screen replay, 3D mask and deepfake detection | same call |
| Score, Real/Spoof verdict, pass flag | `data.score` · `data.result` · `data.pass` |
| Health / machine code / activate / license | `GET /api/v1/health` · `GET /api/v1/license/device-id` · `POST /api/v1/license/activate` · `GET /api/v1/licenseStatus` |
| Which runtime is loaded | `GET /api/v1/backend` |

Score **≥ 0.5** → `result: "Real"`, `pass: true`. Score **< 0.5** → `result: "Spoof"`, `pass: false`.

Liveness inference is `POST /api/v1/liveness/detect`. Shared routes (`/api/v1/health`, `/api/v1/licenseStatus`, `/api/v1/backend`) have no `/v1` segment; every `/api/*` path answers `OPTIONS` for browser preflight.

The call takes one image and nothing else — there is **no model or algorithm to choose**. The runtime fuses every RGB estimator it holds into the single score you get back, and `pass` is `score >= 0.5`, fixed in native code and not settable over HTTP.

Liveness here is **passive only**. There is no active (challenge–response) liveness over HTTP; for that, use the Android or iOS SDKs.

## Before you start

| Step | What you need |
| ---- | ------------- |
| 1 | Windows 10/11 **x64**, Python 3.10+ |
| 2 | The runtime in `.\lib\cpu\` |
| 3 | Start **without** a license, copy the machine code, send it to FaceOnLive, then activate with your license key |

You do **not** need a license to start the API. Product endpoints unlock after you activate.

### System requirements

| Item | Minimum | Recommended |
| ---- | ------- | ----------- |
| CPU | 4 cores | 4 cores |
| RAM | 4 GB | 8 GB |
| Disk | 4 GB | 8 GB |
| OS | Windows 10 x64 | Windows 11 x64 |
| Python | 3.10+ | 3.12 |

Download the runtime archive from the [Releases page](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Windows/releases) and extract it **directly** into `lib\cpu\`. Expected layout:

```text
Face-Liveness-Detection-SDK-Windows/
└── lib/
    └── cpu/
        ├── LiveEngine.dll
        ├── facerec.dll
        ├── livesdk_models.dat
        ├── onnxruntime.dll
        └── ... (VC++ / Sense4 support DLLs from the export)
```

Wrong layout: `lib\cpu\SomeFolder\LiveEngine.dll` (a nested folder breaks local runs).

```bat
dir lib\cpu\LiveEngine.dll
dir lib\cpu\facerec.dll
dir lib\cpu\livesdk_models.dat
```

`run.bat` puts `lib\cpu` on `PATH`.

## Start the API

You can start **without** a license — the server prints your machine code on startup.

```bat
pip install -r requirements.txt
run.bat
```

API: **http://127.0.0.1:8093**

The API starts even if activation fails. Copy the **machine code** (bare base64 machine code) from the log and send it to FaceOnLive. When prompted, paste your license key, or skip and activate later.

## SDK License

Licenses are **offline** and bound to your machine. Offline cryptography is pre-packaged within the SDK — no third-party licensing libraries or external OpenSSL installations are required.

The repository already contains a `license.txt` — you do not create it. Unless the key in it was issued for *your* machine code, activation fails on the first start, the server prints your machine code and asks for your key. Overwrite the file with the key we send you.

### How to get a license

1. **Start the server** ([above](#start-the-api)). A license is not required for the first start.
2. **Copy the machine code** from the terminal — it looks like **bare base64 machine code** — or fetch it with `GET /api/v1/license/device-id`.
3. **Send that machine code** to FaceOnLive. We will issue a license key for that code.
4. **Activate** with the license key:

```bat
:: After run.bat, paste the license key at the terminal prompt. You can try 3 times.

:: Or overwrite .\license.txt — the repo already ships one, and your key replaces it — then:

curl -s -X POST http://127.0.0.1:8093/api/v1/license/activate -H "Content-Type: text/plain" --data-binary @license.txt

:: Or stop the process (Ctrl+C), save license.txt, and run run.bat again
```

Use the machine code from the PC where you will deploy. **Windows machine codes are unique to each PC.**

### License capabilities

This product exposes **liveness** APIs only. A key labelled **Liveness only** or **Recognition + Liveness** unlocks `/api/v1/liveness/detect`; a **Recognition only** key leaves it unavailable here.

```bat
curl -s http://127.0.0.1:8093/api/v1/licenseStatus
```

The Gradio demo shows the same summary as **License:** at the top of the page.

## Try it

### Health

```bat
curl -s http://127.0.0.1:8093/api/v1/health
```

### Liveness

```bat
curl -s -X POST http://127.0.0.1:8093/api/v1/liveness/detect -H "Content-Type: application/json" -d "{\"image\":\"<base64-jpeg>\"}"

:: or multipart, with the file in the `image` field (`file` is accepted too)
curl -s -X POST http://127.0.0.1:8093/api/v1/liveness/detect -F "image=@face.jpg"
```

The native JSON is passed through verbatim:

```json
{ "success": true, "code": 0, "message": "OK", "result": { "score": 0.72, "result": "Real", "pass": true } }
```

Common failures (`success: false`, `data: null`):

| `message` | Meaning |
| --------- | ------- |
| `NO_FACE` | No usable face in the image |
| `Image not suitable` | Missing or undecodable image |

### Security

This API has **no authentication**. By default it listens on **0.0.0.0** — every interface, reachable from your network — and answers browser requests from any origin.

| Variable | Purpose |
| -------- | ------- |
| `FACESDK_BIND_HOST` | Listen address. Default `0.0.0.0`. Set it to `127.0.0.1` for this machine only. |
| `PORT` / `FACESDK_PORT` | API port. Default `8093`. |
| `LICENSE` | A license key (bare base64 license key) or a path to a license file. Default `.\license.txt`. |
| `FP_NO_LICENSE_PROMPT` | Set to `1` to skip the interactive paste prompt — for services and CI. |

Put it behind your own gateway, or bind it to localhost, before exposing it anywhere untrusted.

### Postman

Import [`postman/FaceLiveness-API.postman_collection.json`](postman/FaceLiveness-API.postman_collection.json). See [`postman/README.md`](postman/README.md) for the flow and failure messages.

Default base URL: `http://127.0.0.1:8093`. Liveness: `POST /api/v1/liveness/detect`; licensing: `GET /api/v1/license/device-id`, `POST /api/v1/license/activate`.

### Demo UI (Gradio) — local only

A local FaceOnLive Face Liveness demo in the browser. The API must already be running on port 8093.

```bat
pip install -r requirements-demo.txt
run_demo.bat
```

Open **http://127.0.0.1:9093**. Sample spoof images are in `assets/examples/samples/`.

To change the ports, set them yourself instead of using `run_demo.bat` — CMD:

```bat
set DEMO_PORT=9093
set API_BASE=http://127.0.0.1:8093
python demo.py
```

PowerShell:

```powershell
$env:DEMO_PORT = "9093"
$env:API_BASE = "http://127.0.0.1:8093"
python demo.py
```

Each run shows **Score**, **Result** (`Real` or `Spoof`) and **Pass**, with the raw JSON beside it.

## Setup on your own app

Two ways to call the same engine.

| Path | When to use |
| ---- | ----------- |
| **HTTP API** (`run.bat`) | Any language. Keep the API running and `POST` a base64 JPEG to it. |
| **`sdk.py`** | Python on the **same** Windows machine as `lib\cpu\`. No HTTP hop. |

**HTTP (any language)**

1. Start the API with `run.bat` and activate it once.
2. `POST /api/v1/liveness/detect` with `{"image":"<base64-jpeg>"}`.
3. Read `data.pass` for the verdict, and check `success` / `code` on every response.

**Python in-process**

1. Copy [`sdk.py`](sdk.py) and `lib\cpu\` into your project.
2. Put `lib\cpu` on `PATH` (that is all `run.bat` does).
3. Call `get_machine_code` → `activate` → `init_sdk`, then `liveness`.

The Gradio demo (`demo.py` / `run_demo.bat`) is a local test UI. You do not need it in production.

## About SDK

[`sdk.py`](sdk.py) is the Python binding. Every call returns `0` on success, or an error code.

**1. Get the machine code and request a license**

```python
import sdk

print(sdk.get_machine_code())   # bare base64
```

**2. Activate, then initialize**

```python
ret = sdk.activate("license.txt")   # 0 on success
if ret == 0:
    ret = sdk.init_sdk()            # 0 on success

status = sdk.get_license_status()   # what the key unlocks
```

**3. Score a face**

```python
result = sdk.liveness(base64_image)   # JSON string
```

`data` is `{ "score": <float>, "result": "Real" | "Spoof", "pass": <bool> }`. Every RGB engine in the runtime is run and the scores are combined into that one verdict. Images arrive as base64 JPEG (a `data:` prefix is accepted); anything else is converted and re-encoded, and over 8 MB is downscaled.

HTTP endpoints: `/api/v1/health`, `/api/v1/license/device-id`, `/api/v1/licenseStatus`, `/api/v1/backend`, `/api/v1/license/activate`, `/api/v1/liveness/detect`.

<!-- faceonlive-footer:start -->
---

## More from FaceOnLive

| Product | Platforms |
| ------- | --------- |
| **Face Recognition + Liveness** | [Android](https://github.com/FaceOnLive/Face-Recognition-SDK-Android) · [iOS](https://github.com/FaceOnLive/Face-Recognition-SDK-iOS) · [Flutter](https://github.com/FaceOnLive/Face-Recognition-SDK-Flutter) · [Linux](https://github.com/FaceOnLive/Face-Recognition-SDK-Linux) · [Windows](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows) · [.NET](https://github.com/FaceOnLive/Face-Recognition-SDK-Windows-DotNet) |
| **Face Liveness Detection (anti-spoofing)** | [Android](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Android) · [iOS](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-iOS) · [Linux](https://github.com/FaceOnLive/Face-Liveness-Detection-SDK-Linux) |
| **ID Card, Passport & Driver License** | [Android](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Android) · [iOS](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-iOS) · [Flutter](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Flutter) · [Linux](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Linux) · [Windows](https://github.com/FaceOnLive/ID-Card-Passport-Recognition-SDK-Windows) |
| **ID Document Liveness** | [Linux](https://github.com/FaceOnLive/ID-Document-Liveness-Detection-SDK-Linux) |
| **DeepFake Detection** | [Linux](https://github.com/FaceOnLive/DeepFake-Detection-SDK-Linux) |
| **AI agents & MCP** | [IDV-Agent](https://github.com/FaceOnLive/IDV-Agent) · [solutions.faceonlive.si](https://solutions.faceonlive.si) |

**Website** [faceonlive.com](https://faceonlive.com) · **Docs** [solutions.faceonlive.si/docs](https://solutions.faceonlive.si/docs) · **Demos** [Hugging Face](https://huggingface.co/FaceOnLive) · **Contact** [contact@faceonlive.com](mailto:contact@faceonlive.com) · [LinkedIn](https://www.linkedin.com/company/faceonlive-sdk/) · [X](https://x.com/face_on_live)
<!-- faceonlive-footer:end -->
