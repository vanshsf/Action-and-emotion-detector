# Vision of Vansh — Calibrated Recognition

A professional local web app for real-time **action recognition + object recognition + basic expression recognition** using a real laptop/phone camera.

This version is designed to reduce wrong judgements. It does not randomly force a label when actions overlap. It uses strict evidence gates and shows **Uncertain** when the frame, motion, object context, or visibility is not strong enough.

## What this version includes

- Real camera feed from browser using `getUserMedia`.
- Local pose analysis using MediaPipe Pose.
- Local object recognition using TensorFlow.js + COCO-SSD.
- Optional local expression analysis using MediaPipe FaceMesh.
- Synced skeleton overlay using contain-fit coordinate mapping.
- Correct front-camera mirroring support.
- Person box, object boxes, expression box and framing warnings.
- Action judgement with motion history, confidence smoothing and margin checks.
- Expression column: neutral/focused, smile, surprised, talking, eyes closed, looking down, head tilt.
- Distance/framing column: good distance, too close, too far, feet/knees missing, off center.
- Focus-action testing mode for stand, sit, wave, punch, kick, jump, dance, push-up, phone call, read, type and more.
- Strictness slider to reduce confused predictions.
- 189 action labels and 336 object/context labels in the database.
- 10 technical gallery visuals.
- Mobile camera setup guide.
- Snapshot and session log export.

## Important truth

No browser-only project can honestly guarantee perfect recognition for every possible action and object without a custom trained dataset and real testing footage. This repo is built for practical local demos and portfolio use. It is stronger because it avoids fake certainty: unclear frames remain **Uncertain** rather than giving a wrong label.

For best results, test clear actions first:

- stand
- sit
- squat
- bend
- wave
- clap
- punch
- kick
- jump
- push-up/plank/sleep when body is horizontal
- phone call when phone is visible
- read/notebook when a book/notebook is visible
- typing when laptop/keyboard is visible
- watching screen when TV/phone/laptop is visible

## Setup

```bash
npm config set registry https://registry.npmjs.org/
npm install
npm run check
npm run dev
```

Open:

```text
http://localhost:5173/
```

Detector:

```text
http://localhost:5173/app.html
```

## Phone testing

1. Connect laptop and phone to the same Wi-Fi.
2. Run:

```bash
npm run dev
```

3. Open the Network URL shown in terminal, for example:

```text
http://192.168.1.5:5173/app.html
```

4. Allow camera permission.

If Android Chrome blocks camera on a local network URL, open this on phone:

```text
chrome://flags/#unsafely-treat-insecure-origin-as-secure
```

Enable it and add your local URL:

```text
http://192.168.1.5:5173
```

Restart Chrome and try again.

## How to test accuracy properly

1. Turn on **Grid** once.
2. Check that shoulder/elbow/hip/knee/foot points sit on the real body.
3. Stand 1.5–2.5 metres away from the camera.
4. Keep full body visible.
5. Use good front lighting.
6. Perform one action clearly for 2 seconds.
7. Use **Focus action** if you are testing one action at a time.
8. Increase **Precision strictness** if the app guesses too much.
9. Lower strictness slightly if it stays uncertain too often.

## Commands

```bash
npm run validate
npm run health
npm run sync:test
npm run trial:test
npm run check
npm run build
npm run dev
```

## Validation already used

The repo includes tests for:

- action database count
- object database count
- required app nodes
- coordinate mapping and mirror mapping
- synthetic recognition trials for stand, sit, squat, push-up, wave, punch and jump
- JavaScript syntax checks
- Vite production build

## Known limitations

- COCO-SSD can detect many common objects, but not every small item perfectly. Pen and notebook recognition depends on the model and camera clarity; notebook often maps to book/notebook context.
- Forehead kiss, kiss and hug need multiple people and close face/body context. A single-person pose model cannot prove these perfectly.
- Dance, walk and run need motion history. Hold the action for a few seconds.
- Expression recognition is heuristic from FaceMesh geometry, not a medical/emotional truth detector.
- Phone camera may need HTTPS/secure-origin settings.

## GitHub description

Local real-time action, object and expression recognition workbench using MediaPipe Pose, TensorFlow.js COCO-SSD and FaceMesh. Includes synced camera overlays, strict decision gates, distance/framing guidance, mobile camera support, 189 action labels and 336 object/context labels.

## LinkedIn caption

Built **Vision of Vansh — Calibrated Recognition**, a local browser-based AI workbench for real-time action, object and basic expression recognition. It uses MediaPipe Pose, TensorFlow.js COCO-SSD and FaceMesh with synced overlays, distance/framing guidance, confidence smoothing and strict uncertainty gates so the app does not fake certainty when actions overlap.

