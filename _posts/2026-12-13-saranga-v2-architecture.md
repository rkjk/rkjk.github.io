---
layout: post
title: "Saranga 2.0: Real-Time On-Device Carnatic Raga & Shruti Identification"
date: 2026-12-13 00:00:00 +0530
categories: ml ai audio carnatic
---

*This post covers the architecture and engineering updates behind [Saranga 2.0 / 2.1](#try-it-now) — an offline Android app for real-time Carnatic raga and shruti identification. For background on the original design, see the [Saranga 1.0 architecture post]({% post_url 2026-09-19-saranga-architecture %}).*

> **Update (Dec 21, 2026 — Saranga 2.1):** Saranga 2.1 is now rolling out with our **Gen-2 pre-trained Transformer (`Saranga 2.5`)**, jumping from **67.2% → 80.8% Top-1** on strictly untouched concerts (**73.6% within 20 seconds**, **60.0% within 10 seconds**, and **+34.9 pts on closely related sibling ragas**). Jump to [Section 5: Saranga 2.1 — Gen-2 Pre-Training](#saranga-21) for what changed.

<p align="center">
  <img src="/assets/images/saranga_logo.png" alt="Saranga Logo" width="140" />
</p>

---

## 1. Introduction

Saranga 1.0 showed that a hierarchical Transformer over pitch tokens could identify Carnatic ragas offline on a phone. Real-world use, however, exposed four clear bottlenecks:

1. **Source separation overhead (`htdemucs`).** Isolating vocals from accompaniment required ~248 MB of model weights, 6+ GB of RAM, and 30–90+ seconds before returning a first prediction. It also forced users to manually toggle between *Full Mode* and *Alapana Mode*.
2. **Brittle pitch tracking (`pYIN`).** Classical pitch trackers degrade quickly under loud percussion, dense violin accompaniment, or distant microphones.
3. **No explicit tonic (*shruti*) awareness.** Saranga 1.0 relied only on pitch-shift augmentation for tonic invariance, leaving the model prone to modal-shift errors whenever the underlying `Sa` was ambiguous.
4. **Forced single-label output.** V1 had no clean way to withhold predictions during silence/applause or surface close sibling candidates.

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

### Benchmarks: Saranga 1.0 → 2.0.1 → 2.1

Evaluated on strictly untouched concert recordings (125 tracks across 11 unseen lead artists from CompMusic Saraga 1.5, zero training overlap; `2.0.1` and `2.1` run head-to-head on CPU FP16 ONNX with the identical `FCPE-Carnatic` + `TonicNet-120` pipeline in Concert Mode):

| Metric (125 Unseen Concerts, 244 Ragas) | Saranga 1.0 | Saranga 2.0.1 | **Saranga 2.1** |
| :--- | ---: | ---: | ---: |
| **Top-1 Accuracy (10s)** | — | 38.4% | **60.0%** *(+21.6)* |
| **Top-1 Accuracy (20s)** | — | 51.2% | **73.6%** *(+22.4)* |
| **Top-1 Accuracy (50s)** | — | 66.4% | **80.0%** *(+13.6)* |
| **Top-1 Accuracy (90s)** | 33.6% | 67.2% | **80.8%** *(+13.6)* |
| **Top-3 Accuracy (90s)** | 48.0% | 82.4% | **87.2%** *(+4.8)* |
| **Macro-F1 (90s)** | — | 67.6% | **81.6%** *(+14.0)* |
| **Sibling Raga Accuracy (90s)** | — | 48.0% | **82.8%** *(+34.9)* |
| **Time to Competitive Prediction** | 60–90+ s | ~20 s | **~10 s** |
| **Model Bundle Size (3 ONNX models)** | 247.7 MB | ~57 MB | **~68 MB** |
| **CPU Latency (all 3 models / 1.5s hop)** | ~2,500+ ms | ~90 ms | **~100 ms** |

In **Discovery Mode** (removing the concert prior so all 244 ragas compete equally), Saranga 2.1 reaches **77.6% Top-1 / 85.6% Top-3 / 79.4% Macro-F1** at 90s (up from 65.6% / 80.0% / 65.3% in 2.0.1) with **0.0% false non-music triggers**, and **69.6% Top-1 within 20 seconds**.

---

<a id="saranga-21"></a>
## 5. Saranga 2.1: Gen-2 Pre-Training

Training from scratch on track-level raga IDs alone is information-starved: ~20,000 track labels give very little supervision across ~900 million pitch frames. **Saranga 2.1** upgrades the raga Transformer to a `4L+6G` (`42 MB` FP16 ONNX) Gen-2 model via four changes:

- **Masked-phrase self-supervised pre-training:** Before seeing raga labels, the local encoder is pre-trained across ~2,480 hours of Carnatic pitch contours by masking short `400–800 ms` spans and predicting the missing *svaras* and *gamaka* trajectories (43.6% within ±25c vs. 26.7% for linear interpolation).
- **Order-preserving phrase pooling & kinematics:** Replaces single mean/std window pooling with 4 ordered sub-slots per 3s window plus pitch curvature and local *kampita* swing, preserving *vakra* note order and driving the **+34.9 pt** jump on sibling ragas (*Bhairavi / Mukhari*, *Arabhi / Devagandhari*, *Bilahari / Mohanam*).
- **Training-only *Lakshana* heads (zero runtime cost):** Auxiliary heads jointly supervise parent Melakarta, *Arohana/Avarohana* pitch sets, *bhashanga* foreign notes (*anya-svaras*), and register during training, then are stripped at ONNX export.
- **2× streaming context (`96s`) & `TonicNet-120` training:** Expands active causal memory from `32` to `64` windows (~96s) and trains directly on cached `TonicNet-120` tonic posteriors to match on-device inference.

---

## 6. UI/UX Improvements

- **Live Top-3 shortlist & stability gating:** Displays the top three candidates as audio accumulates, while keeping the main prediction hidden until sufficient musical consensus and tonic certainty are reached.
- **Session-end summary:** Aggregates confident windows into a ranked raga breakdown and modal concert shruti when a session ends — useful for *Ragamalikas* and RTPs. Very short or inconclusive sessions are discarded cleanly.
- **Dark mode & minimal permissions:** High-contrast dark theme designed for dimly lit auditoriums, bundled offline fonts, screen wake-lock during capture, visible app version info in the sidebar and About screen, and microphone-only permissions with zero network calls.

---

## 7. Improvements in Future Versions

There is still plenty of room to push further:

- **Full 72-Melakarta zero-shot coverage:** Extending beyond the 244 concert ragas with a lightweight symbolic *lakshana* layer to recognize all 72 Melakartas — including rare *vivadi* scales like *Kosalam* and *Tanarupi* — without needing large training corpora per rare scale.
- **Automatic Raga-Shift / *Ragamalika* detection:** Combining a periodic short-horizon (12–15s) probe with *svara*-grammar violation checks so long sessions can hold a 96-second memory during a single kriti while seamlessly switching when a *Ragamalika* or new song begins without pressing Reset.
- **Explainability and agentic capabilities:** Moving beyond label + probability toward an interactive Carnatic assistant grounded in acoustic evidence and *lakshana* rules that can explain *why* a raga was chosen — highlighting the *svaras*, resting notes, and characteristic phrases heard — and answer follow-up questions about the performance.
- **iOS & Web support:** Eliminating the heavy source-separation memory overhead makes both an offline Web PWA and an iOS port practical.

---

<a id="try-it-now"></a>
## 8. Try It Now!

Saranga 2.1 is available on Android via Google Play — free, ad-free, and completely offline:

👉 **[Download Saranga on Google Play](https://play.google.com/store/apps/details?id=com.saranga.raga)**

Feedback, bug reports, and edge cases are always welcome in the [saranga-testers Google Group](https://groups.google.com/g/saranga-testers) or directly.

---
