# Third-party files in this folder

These files are unmodified copies, stored locally so the pose sandbox works offline and doesn't depend on outside
servers. They are not part of Chaos Cue Lab's own code.

| File | Source | Owner | License |
|---|---|---|---|
| `vision_bundle.mjs`, `wasm/vision_wasm_internal.js`, `wasm/vision_wasm_internal.wasm` | npm package `@mediapipe/tasks-vision` 1.3.0 (via cdn.jsdelivr.net) | Google LLC | Apache License 2.0 |
| `pose_landmarker_lite.task`, `pose_landmarker_full.task` | storage.googleapis.com/mediapipe-models/pose_landmarker (float16, version 1) | Google LLC | Apache License 2.0 (per the model cards) |

- Full license text: `LICENSE.txt` (Apache License 2.0, copied from the MediaPipe repository, github.com/google-ai-edge/mediapipe).
- Pose Landmarker documentation: https://developers.google.com/edge/mediapipe/solutions/vision/pose_landmarker
- Model cards: https://huggingface.co/litert-community/MediaPipe-PoseLandmarker-Lite and
  https://huggingface.co/litert-community/MediaPipe-PoseLandmarker-Full
- MediaPipe privacy notice: https://goo.gle/mediapipe-privacy

## Citations for the models

- Bazarevsky V, Grishchenko I, Raveendran K, Zhu T, Zhang F, Grundmann M. BlazePose: on-device real-time body pose
  tracking. arXiv:2006.10204. 2020.
- Xu H, Bazavan EG, Zanfir A, Freeman WT, Sukthankar R, Sminchisescu C. GHUM & GHUML: generative 3D human shape and
  articulated pose models. CVPR. 2020:6184-6193.

Downloaded 2026-12-06.

The tool uses each local file that is present and loads any missing one from the web (jsDelivr for the library and
wasm, Google storage for the models). The hosted copy at chriskuenze.com/chaos-cue-lab-pose leaves out the 15 MB
`wasm/vision_wasm_internal.wasm` (and its loader) because it is larger than the upload route allows, so those two
files come from jsDelivr there.
