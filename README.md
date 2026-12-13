# Go2-W Robot Control

My own control software for a **Unitree Go2-W** wheeled-leg robot dog (EDU model). Everything
runs on the robot's onboard **NVIDIA Jetson Orin NX**, with no cloud services and no API keys.

> The source code is kept private. This page describes what it does and how it works.

## What it does

### 🎮 Browser control panel
- Shows the robot's live front camera in the browser.
- Drive with WASD / QE, or use buttons for stand up, lie down, sit, hello, dance and more.
- Written in **C++** on top of Unitree's SDK2. It is the *only* program allowed to send movement
  commands to the robot, so every safety rule lives in one place:
  - hard speed caps on forward, backward, sideways and turning speed
  - a **350 ms dead-man stop**: if commands stop arriving, the robot stops
  - it stops the robot when it exits or the connection drops

### 🗣️ Voice & AI commands
- Say or type commands like *"walk forward one meter and turn left"*.
- A **local LLM** (Qwen3 running in Ollama on the Jetson) turns the words into a plan of actions.
- A parser and safety layer checks the plan: it clamps every number, drops actions it doesn't
  understand, and makes sure the robot never claims to do something it won't do.
- A local **vision-language model** lets the robot describe what it sees and walk toward things
  ("go to the chair"), with the camera guiding each step.

### ✌️ Hand-gesture driving on the GPU
- Hold up **2 fingers** to drive forward and **3 fingers** to back up.
- The robot turns to keep your hand in the middle of its view and stops as soon as you lower
  your hand.
- Runs MediaPipe's hand detector and hand-landmark models as **TensorRT FP16 engines** on the
  Jetson GPU, in batches:
  - It scans the 720p frame as a pyramid of tiles within a fixed time budget, so it finds both
    nearby and faraway hands.
  - It follows a hand from frame to frame once it has found it.
  - If a hand looks possible but unsure, it zooms in on that spot in the next frame.
- Keeps up with the camera: **~14 fps**, **~60 ms per frame** end to end, in the robot's 25 W
  power mode.
- Its accuracy matches the original MediaPipe pipeline to within 1 % of the image.

### 🔁 Always on
- Everything starts when the robot boots and restarts itself if it ever stops.
- The pages are only reachable through an **SSH tunnel** (every server listens on localhost only),
  so nobody else on the network can control the robot.

## How it fits together

```
 Laptop browser ──SSH tunnel──▶ Jetson Orin NX on the robot
                                 ├─ Control panel (C++)  ◀── the only path to the motors
                                 │     ▲        ▲
                                 │     │        │  /move, /stop
                                 ├─ AI helper (Python, local LLM + vision model)
                                 └─ Hand drive (Python, TensorRT on the GPU)
                                       ▲
                    Camera (H.264 multicast) → hardware decoder (GStreamer)
```

## Tech used

C++17 · Unitree SDK2 · Python · TensorRT · CUDA · GStreamer (hardware H.264 decoding) ·
OpenCV · MediaPipe models · Ollama · Qwen3 / Qwen3-VL · aiohttp · JavaScript · Bash · Linux (Jetson)

## Hardware

- Unitree Go2-W EDU
- NVIDIA Jetson Orin NX 16 GB (JetPack 5)
