# 🪐 GANI AURA FX — Intelligent Hand-Tracking AR Dashboard

> **Live Production:** [👉 Run GANI AURA FX Live on Vercel]([https://aura-fx-dashboard.vercel.app](https://aura-fx-dashboard.vercel.app/))  
> **Core Architecture:** MediaPipe Computer Vision, WebRTC Stream, Native Web Audio API, HTML5 Canvas Render Loop  
> **Deployment Status:** `Live & Optimized` | **Target Domain:** WebAR, Spatial Computing, Motion UI

---

## 💡 Project Vision & Problem Solved

### ❌ The Limitation of Standard Web UI
Most modern web applications are confined to traditional hardware inputs like physical mouse clicks, keyboard events, or capacitive touchscreens. As computing shifts toward immersive spatial interactions and Augmented Reality (AR), interfaces need to natively interpret human gestures and vision telemetry directly inside standard browsers without external plugins or heavy executable software.

### ✨ The Enterprise Solution
**GANI AURA FX** is a fully optimized, single-file, zero-dependency WebAR interface. It integrates **Google MediaPipe's Hand Tracking model** to map 21 discrete structural landmarks on a human hand in real-time. 

By running calculation vectors on coordinates (such as distance thresholds between the thumb and index finger), the application translates human micro-gestures into dynamic interactive visual nodes, multi-theme canvas states, and frequency-modulated audio synthesis.

---

## 🛠️ Advanced Engineering Architecture

- 🧠 **High-Frequency Computer Vision Pipeline:** Dynamically binds browser WebRTC camera access to the MediaPipe tracking loop. Captures frame inputs at native device frame rates to extract multi-dimensional coordinate arrays with microsecond latency.
- 🎨 **Mathematical Canvas Rendering Engine:** Utilizes advanced HTML5 2D Canvas rendering context (`requestAnimationFrame`) to compute geometric overlays, high-density particle arrays (sparks), and smooth alpha-blended custom aura glow effects based on hand proximity data.
- 🎵 **Reactive Web Audio Synthesizer:** Built a pure serverless audio node layout using the native browser `AudioContext`. It dynamically instantiates `OscillatorNode` and `GainNode` structures, translating hand coordinate movements into real-time interactive sound frequencies.
- 🎛️ **CSS3 Custom Property Theme Pipeline:** Features a state-driven theme engine (Cyberpunk Neon, Solar Flare, Emerald Matrix) that maps live visual states directly into CSS variables, executing seamless UI transitions without reloading DOM trees.

---

## 📂 Production Directory Map

This project is built using high-performance engineering principles where the core logic, layout, and rendering states are compiled cleanly within a single production-ready ecosystem:
```focused-tech
├── 📄 index.html            # Main entry point (Production UI, Tracking Core, Audio Synthesis Engine)
└── 📄 README.md             # Architecture documentation and deployment guidelines
