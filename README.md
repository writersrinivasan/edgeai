# Edge AI — Real-time Object Detection in the Browser

> Run a full AI vision model **entirely on your device** — no server, no cloud, no data leaves your browser.

![Edge AI Demo](https://img.shields.io/badge/TensorFlow.js-4.17-orange?logo=tensorflow)
![COCO-SSD](https://img.shields.io/badge/Model-COCO--SSD%20v2-blue)
![No backend](https://img.shields.io/badge/Backend-None-green)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

---

## Problem Statement

Traditional AI vision pipelines send every video frame to a remote server for inference. This introduces:

| Problem | Impact |
|---|---|
| **Latency** | Round-trip to cloud adds 100–500 ms per frame |
| **Bandwidth cost** | Continuous video upload drains network and battery |
| **Privacy risk** | Raw video frames leave the user's device |
| **Availability** | Offline = broken; server downtime = broken |

**This project solves all four** by running inference at the edge — inside the browser itself — using TensorFlow.js and the COCO-SSD model backed by MobileNet v2.

---

## What It Does

- Accesses the device webcam via the `getUserMedia` API
- Loads **COCO-SSD (MobileNet v2)** — a pre-trained model capable of detecting **80 everyday object classes**
- Runs inference on every frame using `requestAnimationFrame` (up to real-time speed)
- Draws color-coded **bounding boxes + confidence labels** directly onto a `<canvas>` overlay
- Displays live **FPS**, **inference latency (ms)**, object count, and a scrolling detection list
- Includes a **confidence threshold slider** (10–90%) to filter weak predictions
- **Snapshot button** — download the current frame with all detections drawn on it

All processing happens in the browser. Zero bytes of video are transmitted to any server.

---

## Live Architecture

```
┌────────────────────────────────────────────────┐
│                  Browser (Edge Device)          │
│                                                │
│  Webcam ──► getUserMedia ──► <video> element   │
│                                    │           │
│                             TensorFlow.js      │
│                          COCO-SSD inference    │
│                                    │           │
│                        Bounding boxes drawn    │
│                        on <canvas> overlay     │
│                                                │
│  No network calls for inference                │
└────────────────────────────────────────────────┘
```

---

## Detected Object Classes (80 total)

Person, bicycle, car, motorcycle, airplane, bus, train, truck, boat, traffic light, fire hydrant, stop sign, parking meter, bench, bird, cat, dog, horse, sheep, cow, elephant, bear, zebra, giraffe, backpack, umbrella, handbag, tie, suitcase, frisbee, skis, snowboard, sports ball, kite, baseball bat, baseball glove, skateboard, surfboard, tennis racket, bottle, wine glass, cup, fork, knife, spoon, bowl, banana, apple, sandwich, orange, broccoli, carrot, hot dog, pizza, donut, cake, chair, couch, potted plant, bed, dining table, toilet, TV, laptop, mouse, remote, keyboard, cell phone, microwave, oven, toaster, sink, refrigerator, book, clock, vase, scissors, teddy bear, hair drier, toothbrush.

---

## Getting Started

### Option 1 — Open directly (simplest)

```bash
# Clone the repo
git clone https://github.com/writersrinivasan/edgeai.git
cd edgeai

# Serve with Python (any static server works)
python -m http.server 8765

# Open in browser
# http://localhost:8765/
```

### Option 2 — Node.js serve

```bash
npx serve .
# Open the URL shown in the terminal
```

### Option 3 — VS Code Live Server

Install the **Live Server** extension, right-click `index.html` → **Open with Live Server**.

> **Important:** The webcam API (`getUserMedia`) requires either `localhost` or an `https://` origin. Do **not** open `index.html` as a `file://` URL — the camera will be blocked.

---

## Usage

1. Open the app in a browser (Chrome, Edge, or Firefox recommended)
2. Wait ~2–5 seconds for the COCO-SSD model to load (watch the status bar)
3. Click **▶ Start Camera** and grant webcam permission
4. Point at objects — the model detects them in real-time
5. Adjust the **Confidence Threshold** slider to control sensitivity
6. Click **📸 Snapshot** to download the current detection frame

---

## Tech Stack

| Layer | Technology |
|---|---|
| Model | [COCO-SSD v2](https://github.com/tensorflow/tfjs-models/tree/master/coco-ssd) (MobileNet v2 backbone) |
| Inference runtime | [TensorFlow.js 4.17](https://www.tensorflow.org/js) — WebGL/WASM/CPU backends |
| UI | Vanilla HTML5 + CSS3 + JavaScript (zero dependencies) |
| Camera | `MediaDevices.getUserMedia` Web API |
| Rendering | `<canvas>` 2D context |

---

## Performance

Performance depends on the device GPU/CPU. Typical numbers:

| Device | Inference | FPS |
|---|---|---|
| Desktop (discrete GPU) | 20–40 ms | 20–40 |
| Laptop (integrated GPU) | 50–100 ms | 10–20 |
| Mobile (mid-range) | 100–200 ms | 5–10 |

TensorFlow.js automatically selects the best backend: **WebGL** (GPU) → **WASM** → **CPU**.

---

## Project Structure

```
edgeai/
└── index.html     # Complete app — HTML, CSS, and JS in one file
└── README.md      # This file
```

The entire app is a single self-contained HTML file. No build step, no `node_modules`, no bundler.

---

## Key Edge AI Concepts Demonstrated

- **On-device inference** — model weights are downloaded once, cached by the browser, and run locally
- **Privacy-preserving AI** — webcam frames never leave the device
- **Hardware acceleration** — TensorFlow.js uses the device GPU via WebGL automatically
- **Offline capability** — after first load the app works without internet (model is cached)
- **Latency reduction** — no network round-trip means detection is bounded only by hardware speed

---

## License

MIT — free to use, modify, and distribute.
