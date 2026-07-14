# CPR Score Lab — Measurement and Scoring Specification

**Version 1.0 · Training and education use only. Not a medical device.**

This document specifies the metrics, landmark pipeline, signal processing, scoring rubric and
validation protocol for camera-based CPR compression quality assessment. It is written to double
as the Methods seed for the accompanying manuscript.

---

## 1. Guideline targets

Scoring is referenced to the European Resuscitation Council Guidelines 2021 (Basic Life Support)
and the AHA 2020 Guidelines for CPR and ECC, which specify for adult CPR:

| Quantity | Target |
|---|---|
| Compression rate | 100–120 min⁻¹ |
| Compression depth | 5–6 cm (approx. 1/3 AP chest diameter) |
| Chest recoil | complete release between compressions; avoid leaning |
| Interruptions | minimise; chest-compression fraction (CCF) as high as possible (≥ 80 % in high-performance teams; ≥ 60 % minimum) |
| Posture | arms straight, shoulders vertically over the sternum |

## 2. Camera set-up and landmark pipeline

- **View:** lateral (side-on), 1.5–2.5 m from the rescuer, rescuer's working side toward the
  camera, so that shoulder, elbow, wrist and hip are visible in profile.
- **Model:** MediaPipe Pose Landmarker (lite, float16), BlazePose 33-landmark topology, running
  fully on-device in the browser (`runningMode: VIDEO`, one pose). No video frames leave the device.
- **Landmarks used:** shoulders (11, 12), elbows (13, 14), wrists (15, 16), hips (23, 24).
- **Side selection:** per frame, the side with the higher summed wrist + elbow visibility is used.
- **Primary signal:** normalised image-space vertical wrist coordinate `y(t)` (image y increases
  downward, so compression increases `y`).
- **Posture signal:** elbow angle = angle at the elbow between the shoulder and wrist vectors,
  in degrees; 180° = fully straight.

## 3. Signal processing

All processing is causal and runs in real time at camera frame rate (~30 Hz).

1. **Smoothing.** Fast exponential moving average on `y`: `ŷ ← ŷ + α(y − ŷ)`, α = 0.6.
   Light smoothing is deliberate: heavier smoothing attenuates peak amplitude in a
   rate-dependent way (measured ≈ 10 % at 80 min⁻¹ vs ≈ 16 % at 140 min⁻¹ on synthetic pulses).
   Because depth is always expressed **relative to a calibration measured through the identical
   pipeline**, the common-mode part of this attenuation cancels.
2. **Baseline.** Rest baseline `b` is captured at session start (rescuer's hands resting on the
   chest, fully released) and thereafter drifts only via a slow EMA (α_b = 0.015) that is gated to
   update **only while hands-off** (no compression within the last 1.5 s) and near rest
   (|φ| < 0.3 · reference amplitude). Gating is essential: an ungated baseline absorbs a
   sustained lean, which would report falsely complete recoil — precisely the error the recoil
   metric exists to detect.
3. **Displacement.** `φ(t) = ŷ(t) − b`, positive during compression.
4. **Cycle segmentation.** Peak–trough alternation with relative hysteresis
   `h = max(0.25 · A_ref, h_min)`, where `A_ref` is the calibration amplitude (or, uncalibrated,
   a decaying running maximum of |φ|). A peak is confirmed when φ falls `h` below its running
   maximum; a trough when φ rises `h` above its running minimum. Relative hysteresis (rather
   than absolute on/off thresholds) keeps segmentation robust under incomplete recoil, where φ
   never returns to zero between compressions.
5. **Per-cycle quantities.** For each cycle *k* with confirmed peak `p_k` (time `t_k`) and the
   following release trough `q_k`:
   - depth `D_k = p_k` (baseline-referenced, i.e. from full release);
   - period `T_k = t_k − t_{k−1}`;
   - recoil `R_k = 1 − max(0, q_k)/D_k`.

## 4. Session metrics

Over a session of duration `T` containing cycles `k = 1..N`:

- **Rate** = 60 / median(`T_k`), with periods outside [0.2, 2.5] s discarded (median for
  robustness to pauses and detection outliers).
- **Depth %** = 100 · median(`D_k`) / `A_cal`, where `A_cal` is the calibration amplitude
  (§5). Reported also in cm as depth % × target depth (default 5.5 cm).
- **Recoil %** = 100 · median(`R_k`).
- **CCF %** = 100 · (hands-on time)/T, where hands-on time accumulates inter-compression
  intervals ≤ 1.5 s; gaps > 1.5 s count as interruptions.
- **Arm posture** = mean elbow angle over the session.

## 5. Depth calibration

Absolute depth is not observable from a monocular camera without a scale reference. The app
therefore calibrates against the manikin: the trainee performs **five compressions to the
manikin's depth click** (its certified 5–6 cm target); the median cycle amplitude through the
identical pipeline becomes `A_cal` ≡ 100 %. This is honest and traceable: the manikin's click
mechanism is the depth ground truth, and the app measures *relative adherence* to it. Without
calibration the app reports depth in relative units only and re-normalises the rubric weights
(§6).

## 6. Scoring rubric

Each sub-score is a piecewise-linear credit function: full credit inside the guideline band,
zero beyond a clearly deficient bound, linear in between.

| Metric | Full credit | Zero credit | Weight | Weight (uncalibrated) |
|---|---|---|---|---|
| Rate | 100–120 min⁻¹ | ≤ 60 or ≥ 160 | 25 | 35 |
| Depth | 90–110 % | ≤ 50 % or ≥ 150 % | 30 | — |
| Recoil | ≥ 90 % | ≤ 50 % | 20 | 30 |
| CCF | ≥ 80 % | ≤ 40 % | 15 | 20 |
| Arm posture | ≥ 165° | ≤ 120° | 10 | 15 |

Overall score = 100 · Σ wᵢ sᵢ / Σ wᵢ over available metrics, rounded. Grades: ≥ 90 excellent,
≥ 75 good, ≥ 60 adequate, < 60 needs practice.

## 7. Engine verification (headless)

The scoring engine is a dependency-free JavaScript module unit-tested in Node against synthetic
wrist trajectories (raised-sine compression pulses, 30 Hz), with calibration measured through
the same pipeline as in the app:

| Case | Ground truth | Engine output |
|---|---|---|
| Guideline-perfect, 60 s | 110 min⁻¹, 100 %, recoil 100 %, no pauses | 112.5 min⁻¹, 106.6 %, recoil 98.7 %, CCF 95.4 %, score 100 |
| Deficient, 60 s + 4 s pause | 140 min⁻¹, 60 %, recoil 70 % | 138.5 min⁻¹, 63.8 %, recoil 66.6 %, CCF 89.1 %, score 57 |

## 8. Planned validation study

- **Design:** cross-sectional criterion-validity + usability study, 20–30 participants
  (medical/nursing students and instructors), 2 × 2-min sessions each.
- **Criterion standard:** instrumented QCPR manikin feedback (e.g. Resusci Anne QCPR with
  SkillReporter) recorded simultaneously.
- **Primary analyses:** ICC(2,1) and Bland–Altman agreement per metric (rate, depth %, recoil,
  CCF) between app and manikin; secondary: SUS usability score; inter-device repeatability.
- **A priori acceptance:** ICC ≥ 0.80 for rate and depth %; mean absolute rate error ≤ 5 min⁻¹.

## 9. Known limitations

1. Depth is relative to a manikin-click calibration, not absolute displacement; changing camera
   position after calibration invalidates it.
2. Lateral view is required; hand-position-on-sternum is not assessed in v1 (needs an overhead
   or frontal view and is planned for v2).
3. Wrist motion is a proxy for sternum displacement; slack between hand and chest introduces
   error at very shallow depths.
4. Rate-dependent smoothing attenuation partially cancels through calibration but adds a small
   bias if session rate differs greatly from calibration rate (quantified in §3.1).
5. Not for clinical use, and not a substitute for instructor assessment.

## 10. Privacy

All inference runs on-device (WebAssembly). No video, images or landmarks are transmitted or
stored; session summaries exist only in the page until the user exports them.
