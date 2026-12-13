---
layout: post
title: "Saranga 2.0: Real-Time On-Device Carnatic Raga & Shruti Identification"
date: 2026-12-13 00:00:00 +0530
categories: ml ai audio carnatic
---

*This post covers the architecture and engineering updates behind [Saranga 2.0](#try-it-now) — an offline Android app for real-time Carnatic raga and shruti identification. For background on the original design, see the [Saranga 1.0 architecture post]({% post_url 2026-09-19-saranga-architecture %}).*

<p align="center">
  <img src="/assets/images/saranga_logo.png" alt="Saranga Logo" width="140" />
</p>

---

## 1. Why Rewrite Saranga?

Saranga 1.0 showed that a hierarchical Transformer over pitch tokens could identify Carnatic ragas offline on a phone. Real-world use, however, exposed four clear bottlenecks:

1. **Source separation overhead (`htdemucs`).** Isolating vocals from accompaniment required ~248 MB of model weights, 6+ GB of RAM, and 30–90+ seconds before returning a first prediction. It also forced users to manually toggle between *Full Mode* and *Alapana Mode*.
2. **Brittle pitch tracking (`pYIN`).** Classical pitch trackers degrade quickly under loud percussion, dense violin accompaniment, or distant microphones.
3. **No explicit tonic (*shruti*) awareness.** Saranga 1.0 relied only on pitch-shift augmentation for tonic invariance, leaving the model prone to modal-shift errors whenever the underlying `Sa` was ambiguous.
4. **Forced single-label output.** V1 had no clean way to withhold predictions during silence/applause or surface close sibling candidates.

**Saranga 2.0** replaces the entire inference stack while remaining 100% offline on-device.

---

## 2. Updated On-Device Pipeline

Saranga 2.0 runs three compact FP16 ONNX models inside a custom C++ engine linked into Flutter via Dart FFI:

```
  [Microphone Input]
          │
          ├──────────────────────────┐
          ▼                          ▼
  +--------------------+    +--------------------+
  |  Neural Pitch      |    |  Neural Shruti     |
  |  Extractor         |    |  Estimator         |
  |  (polyphonic F0)   |    |  (candidate tonics)|
  +---------+----------+    +---------+----------+
            │                         │
            └────────────┬────────────┘
                         ▼
             +----------------------+
             |  Streaming Raga      |
             |  Transformer         |
             +----------+-----------+
                        │
                        ▼
        [Live Top-3 Ragas + Shruti + Status]
```

### Removing Source Separation

Replacing `htdemucs + pYIN` with a **polyphonic neural pitch extractor** (based on FCPE and adapted for Carnatic vocal *gamakas*) eliminates the need for source separation altogether. The pitch tracker follows the primary melody directly through mridangam, violin, and tanpura. As a result, the old *Alapana* vs. *Full Mode* split is gone — a single live mode handles both unaccompanied passages and full concerts, with far lower memory usage.

---

## 3. Automatic Shruti (Tonic) Estimation

In Carnatic music, every *svara* is defined relative to the tonic (`Sa`). Classical DSP drone-comb heuristics work well when a clear tanpura is audible, but drop sharply when listening starts mid-phrase, in noisy rooms, or when the tanpura is buried under vocals and percussion.

To handle this reliably, Saranga 2.0 adds a lightweight (`~0.5 MB`) neural tonic estimator built on a **Harmonic Constant-Q Transform (HCQT) 2D CNN** architecture (following [Bittner et al., 2017](https://zenodo.org/records/1415654) and [Riou et al., 2023](https://arxiv.org/abs/2309.02265)). It was trained on tonic-annotated Carnatic recordings combined with high-confidence self-supervised concert data, including mixes with the tanpura heavily attenuated so the model learns from vocal cadences and percussion tuning as well as the drone.

Compared to classical DSP comb heuristics on held-out concert recordings, the neural estimator improves tonic accuracy by **+12–14 percentage points** on short mid-song and weak-tanpura segments, while placing the true tonic inside its top candidates over **97%** of the time. Auto-tonic is recommended for most sessions since it handles shifting contexts — including *madhyama shruti* pieces — automatically, though a 1-tap manual override is also available if needed.

---

## 4. Raga Model Improvements

The raga classifier itself (`~31 MB` FP16 ONNX, covering 244 ragas plus a non-music class) was redesigned around a few key upgrades:

- **Multi-hypothesis tonic conditioning:** Rather than committing to a single hard tonic guess up front, the model evaluates the top candidate tonics in parallel and combines acoustic tonic evidence with melodic context.
- **Directional pitch-class features:** Cumulative pitch-class distributions are split into ascending, descending, and sustained (*nyasa*) components, preserving *Arohana/Avarohana* asymmetry that helps separate sibling ragas.
- **Concert Mode vs. Discovery Mode:** Training with balanced class weighting prevents rare ragas from collapsing, while inference decouples the class prior — **Concert Mode** (default) applies a gentle concert-frequency prior, and **Discovery Mode** removes the prior so rare ragas compete equally.
- **Smaller, faster real-time streaming:** The full 3-model stack cuts the model footprint by **~77%** and runs **~25–30× faster** on CPU, allowing continuous real-time inference with minimal battery footprint. Beyond the active attention window, a rolling belief state continues refining confidence over long performances while still adapting when the raga changes.

### Saranga 2.0 vs. Saranga 1.0

Evaluated on strictly untouched concert recordings (125 tracks across 11 unseen artists from CompMusic Saraga 1.5, zero training overlap):

| Metric | Saranga 1.0 | Saranga 2.0 |
| :--- | ---: | ---: |
| **Top-1 Accuracy (244 ragas)** | 33.6% | **64.8%** |
| **Top-3 Accuracy (244 ragas)** | 48.0% | **84.0%** |
| **Time to Competitive Prediction** | 60–90+ s | **~20 s** |
| **Model Bundle Size** | 247.7 MB | **~57 MB** |
| **CPU Latency (1 thread / hop)** | ~2,500+ ms | **~100 ms** |

Notably, Saranga 2.0 reaches **52.0% Top-1 / 69.6% Top-3 within 20 seconds** of live audio — already ahead of Saranga 1.0's full 90-second pipeline.

---

## 5. UI/UX Improvements

- **Live Top-3 shortlist & stability gating:** Displays the top three candidates as audio accumulates, while keeping the main prediction hidden until sufficient musical consensus and tonic certainty are reached.
- **Session-end summary:** Aggregates confident windows into a ranked raga breakdown and modal concert shruti when a session ends — useful for *Ragamalikas* and RTPs. Very short or inconclusive sessions are discarded cleanly.
- **Dark mode & minimal permissions:** High-contrast dark theme designed for dimly lit auditoriums, bundled offline fonts, screen wake-lock during capture, and microphone-only permissions with zero network calls.

---

## 6. Improvements in Future Versions

There is still plenty of room to improve:

- **Broader data & phrase-contrast training:** Expanding data coverage and adding phrase-contrast training for sharper recognition on closely related and rare ragas.
- **Explainability and agentic capabilities:** Moving beyond label + probability toward an interactive Carnatic assistant that can explain *why* a raga was chosen — highlighting the *svaras*, resting notes, and characteristic phrases heard — and answer follow-up questions about the performance.
- **iOS support:** Eliminating the heavy source-separation memory overhead makes an iOS port practical.

---

<a id="try-it-now"></a>
## 7. Try It Now!

Saranga 2.0 is available on Android via Google Play — free, ad-free, and completely offline:

👉 **[Download Saranga on Google Play](https://play.google.com/store/apps/details?id=com.saranga.raga)**

Feedback, bug reports, and edge cases are always welcome in the [saranga-testers Google Group](https://groups.google.com/g/saranga-testers) or directly.

---
