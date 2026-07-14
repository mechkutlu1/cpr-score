# CPR Score Lab

Camera-based CPR compression quality scoring in the browser: **rate, depth, recoil,
chest-compression fraction and arm posture**, referenced to ERC 2021 / AHA 2020 guideline
targets. Runs fully on-device (MediaPipe Pose, WebAssembly) — no video ever leaves the phone.

> **Training and education use only.** Not a medical device. Never use during actual
> resuscitation. See `SPEC.md` for the full measurement and scoring specification.

## Repository contents

```
cpr-score/
├── index.html     ← entire app (single file, no build step)
├── manifest.json  ← PWA manifest (home-screen install)
├── sw.js          ← service worker (offline app shell)
├── icon-192.png / icon-512.png
├── SPEC.md        ← metrics, pipeline, rubric, validation protocol
├── README.md
└── .nojekyll
```

## Deploy to GitHub Pages

1. Create a new **public** repository (e.g. `cpr-score`).
2. Upload **all files in this folder** (Add file → Upload files → commit).
3. **Settings → Pages → Build and deployment:** Source = *Deploy from a branch*,
   Branch = `main`, Folder = `/ (root)` → Save.
4. After ~1 minute the app is live at `https://<username>.github.io/cpr-score/`.

The camera requires HTTPS, which GitHub Pages provides. On first load the pose model
(~5 MB) downloads from the MediaPipe CDN; afterwards the service worker serves the app
shell offline.

## Using the app

1. **Start camera** — place the phone side-on, 1.5–2.5 m away, rescuer's working side
   toward the camera (shoulder, elbow, wrist, hip visible).
2. **Calibrate depth** — perform 5 compressions to the manikin's click; the median
   amplitude becomes the 100 % depth reference.
3. **Begin session** — start with hands resting on the manikin (fully released), then
   compress for 60–120 s. The metronome (110 min⁻¹) is optional.
4. **End session** — the Results tab scores the session against the ERC rubric, with
   per-cycle CSV export and a summary JSON for study logging.

**Demo mode** synthesises a wrist trajectory with adjustable rate/depth/recoil and feeds
it through the identical scoring engine — useful for demonstrations, teaching the rubric,
and reviewer inspection without a manikin.

## Engine verification

The scoring engine is dependency-free and unit-tested headlessly in Node against synthetic
compression signals (see `SPEC.md` §7): a guideline-perfect session scores 100 with rate
error ≤ 2.5 min⁻¹ and depth error ≤ 7 %; a deficient session (140 min⁻¹, 60 % depth, 70 %
recoil, 4 s pause) is detected within tolerance on every metric.

## Licence

MIT. If you use this tool in teaching or research, please cite the accompanying paper
(reference to follow).
