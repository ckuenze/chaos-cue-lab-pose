# Chaos Cue Lab: pose pilot (sandbox)

**Live (unlisted):** https://chriskuenze.com/chaos-cue-lab-pose/
**Public tool:** https://chriskuenze.com/chaos-cue-lab/

A pilot version of Chaos Cue Lab, a decision-cue tool for rehabilitation after ACL reconstruction. It adds camera-based
pose tracking that suggests scores and measures movement times. **For testing only. It has not been validated and is
not for clinical decisions.**

- Everything runs in the browser. Video, body positions and patient details stay on the device unless you save them.
- Use Chrome or Edge. The camera needs https (this page) or localhost.
- Each report carries a tool version (`pose-pilot …`). Record it with study materials, since this page may change.

## What's in it

- Guided clinic flow (Patient → Test setup → Camera and display → Run → Results) or an "All settings" research layout.
- Five stations: Go / No-Go (with a simple-reaction option), Direction, Recall Under Load, Rule Caller, Stroop.
- Pose suggestions for Go / No-Go and Direction: required camera setup and calibration, settle wait between cues,
  movement and takeoff times, blind scoring, and agreement with the moderator.
- Practice cues, a fixed cue order option, decision cost, a screen delay check, CSV/PDF reports and a de-identified
  research export.

## Credits and licenses

- **Author:** Christopher Kuenze, PhD, ATC, FNATA, University of Virginia. Station designs draw on the published research
  listed on the Evidence tab; the cited authors did not develop or endorse the tool.
- **Built with AI assistance:** code and on-screen text drafted with Claude (Anthropic) under the author's direction;
  the author designed the stations, chose the evidence, and reviewed and tested the tool.
- **Pose tracking:** MediaPipe Tasks Vision 1.3.0 and the Pose Landmarker Lite/Full models (Google LLC, Apache License
  2.0), used unmodified. See `mediapipe/NOTICE.md` and `mediapipe/LICENSE.txt`. The wasm runtime loads from jsDelivr.
- **Color-blind friendly colors:** Okabe-Ito palette (Okabe M, Ito K. Color Universal Design. J*Fly; 2008).
- **Standard colors:** University of Virginia brand colors. **Spoken cues:** the browser's built-in voices.
