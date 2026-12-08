# POC 2: Face movement driving a 2D character (THA4 + MediaPipe)

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/dgamketelaars-star/POC-2----Face-movement-2D-THA4-MediaPipe-/blob/main/poc2_face_to_character.ipynb)

A proof of concept that animates a single static 2D character image with a real person's face
movements: blinking, mouth movement, eyebrows and head turns. There is no manual rigging and no
per-character training: one PNG of the character and a short face video are enough.

## How it works

```
Recorded face video (~10 s)
   │  per frame
   ▼
MediaPipe Face Landmarker ──▶ 52 blendshapes + head transform matrix
   │
   ▼
THA4 MediaPoseFacePoseConverter00 ──▶ 45-dim THA4 pose vector
   │
   ▼
THA4 poser (zero-shot teacher model) + 512×512 character PNG ──▶ posed RGBA frame
   │
   ▼
Composite on white ──▶ animated character MP4
```

The pose mapping is not reimplemented: the notebook reuses the converter from
[talking-head-anime-4-demo](https://github.com/pkhungurn/talking-head-anime-4-demo) unchanged. Only
the input (a recorded video file instead of a live webcam) and the output (an MP4 file instead of a
desktop window) are swapped.

## Running it

1. Open the notebook in Colab with the button above.
2. Select a GPU runtime: **Runtime → Change runtime type → GPU** (a T4 is enough; CPU is too slow).
3. Upload two files to the Colab session (left sidebar → Files):
   - a **512×512 RGBA PNG** of the character, prepared for THA4 (named `1000082283_tha512.png` in
     the notebook; change `CHARACTER_IMAGE_PATH` to use your own);
   - a **~10 second front-facing face video** with decent lighting (`VIDEO_PATH`).
4. Run all cells. The notebook clones THA4, downloads the model checkpoints and the MediaPipe Face
   Landmarker model, and writes the result to `/content/ditisweety_output.mp4`.

## Success criterion

Does the character visibly and recognisably copy the blinking, mouth movement, eyebrow motion and
head turns from the source video? That is the only question this POC answers. A UI, OBS
integration, a virtual camera and live webcam input are out of scope.

## Notes and limitations

- MediaPipe runs in stateless `IMAGE` mode per frame, which is simpler for a recorded file but a
  little less smooth than `VIDEO` mode.
- Frames without a detected face reuse the last known pose.
- THA4 imports `wx` only for type hints and an unused GUI method, so the notebook stubs it out
  instead of installing wxPython in Colab.
- The character image and face video are not included in this repository.

## Tech stack

Python · Google Colab (GPU) · PyTorch · MediaPipe Face Landmarker · OpenCV · imageio / FFmpeg ·
Talking Head(?) Anime 4 (THA4)

## Credits

- **Talking Head(?) Anime 4** by Pramook Khungurn:
  [talking-head-anime-4-demo](https://github.com/pkhungurn/talking-head-anime-4-demo). The code
  and model checkpoints are downloaded at runtime and are not redistributed here; see that
  repository for their license terms.
- **MediaPipe Face Landmarker** by Google: model downloaded at runtime from Google's model storage.
