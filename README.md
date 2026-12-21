# Driver Drowsiness Detection

Watches a driver's eyes through a webcam and sounds an alarm when they stay closed too long. Built with MediaPipe Face Mesh, OpenCV and the Eye Aspect Ratio, no training data needed.

![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-Face%20Mesh-0097A7)
![OpenCV](https://img.shields.io/badge/OpenCV-real--time-5C3EE8?logo=opencv&logoColor=white)

## How it detects drowsiness

1. **Face landmarks.** `mp.solutions.face_mesh.FaceMesh` with `max_num_faces=1` and `refine_landmarks=True` returns 468 points per face per frame.
2. **Six points per eye.** Left eye uses landmarks `[33, 160, 158, 133, 153, 144]`, right eye `[362, 385, 387, 263, 373, 380]`, the standard EAR set: two horizontal corners, four vertical lid points.
3. **Eye Aspect Ratio per eye.**

   ```
   EAR = (|p2 - p6| + |p3 - p5|) / (2 * |p1 - p4|)
   ```

   The denominator is the eye width, so the ratio is scale invariant: it holds whether the driver is close to the camera or far. An open eye sits near 0.3, a closed eye drops toward 0.1.
4. **Both eyes must be closed.** A single low EAR is a wink or a bad landmark, so the alarm only arms when `EAR_left < 0.20` **and** `EAR_right < 0.20`. A zero eye width is skipped, which stops a divide-by-zero on a bad frame.
5. **A timer, not a frame count.** The closure start time is recorded on the first closed frame and reset on any open frame, so `closed_duration` is real seconds, not a frame count that changes with frame rate.
6. **Alert at 1.5 s.** Past the limit the frame gets a red "DROWSINESS ALERT !!!" and a daemon thread starts a repeating 1200 Hz beep, so the alarm keeps sounding without blocking the video loop. One thread only: the `ALARM_ON` flag stops it re-spawning every frame.
7. **Live readout.** Average EAR and closed time are drawn on the frame, which makes threshold tuning visible while you sit in front of the camera.

## Stack

| Layer | Choice |
|---|---|
| Face landmarks | MediaPipe Face Mesh |
| Video and drawing | OpenCV |
| Alarm | `winsound` in a background thread |

## Run it

```bash
git clone https://github.com/mostafa-3bdelaal/Driver-Drowsiness-Detection.git
cd Driver-Drowsiness-Detection
pip install -r requirements.txt
python main.py
```

Press `q` to quit. The window is resizable, and the frame is mirrored so movement feels natural.

## Tuning

| Setting | Default | Meaning |
|---|---|---|
| `ALARM_THRESHOLD` | 0.20 | EAR below this counts as closed |
| `CLOSED_TIME_LIMIT` | 1.5 s | how long both eyes must stay closed |
| `winsound.Beep(1200, 300)` | 1200 Hz, 300 ms | alarm tone |

EAR thresholds vary a little between people and with glasses. Sit in front of the camera, watch the printed EAR for open and closed eyes, and set the threshold roughly halfway between them. A longer `CLOSED_TIME_LIMIT` (2 to 2.5 s) cuts false alarms on normal blinking.

## Limitations

- The alarm uses `winsound`, which is Windows only. On macOS or Linux, swap that call for `playsound` with a short audio file.
- Thresholds are fixed per run; a per-driver calibration step would be more reliable with glasses or heavy eyelids.
- Single face, frontal. A head turned away means no landmarks and no detection.
- Fatigue shows in yawning and head nodding too; eyes alone miss some of it.

## Author

Mostafa Ahmed, AI engineer.
