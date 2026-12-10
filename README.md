# SootSniffer

A low-cost particle counter built on a Raspberry Pi 5 and a 100× camera lens. It images a backlit sample slide, detects soot and dust particles with OpenCV, and streams an annotated live count to any browser on the network. Built to monitor soot near fireplaces.

## Why
Soot from combustion (vehicles, fires, stoves, industry) is linked to respiratory and cardiovascular problems, but most people can't measure it. Commercial particle counters are expensive and only show a number. SootSniffer is cheap and shows you every particle it counts.

## Features
- Live MJPEG video feed on port 8000, viewable from the Pi or another device
- Each detected particle circled in green, with the count and timestamp on every frame
- Count logged to `particle_log.csv` once per second
- Annotated frame saved to `particle_images/` every 30 s
- Adjustable size limits, darkness threshold, and exposure
- Runs headless; controlled remotely with Raspberry Pi Connect

## Hardware
| Part | Notes |
|---|---|
| Raspberry Pi 5 | Needs the official 5 V 5 A supply, or the camera can drop out |
| Raspberry Pi HQ Camera (CS mount) | Ribbon cable in CAM/DISP 0 |
| 100× lens | The camera takes the place of a microscope eyepiece |
| Battery-powered LED backlight | Shines through the slide |
| Glass slides and coverslips | Sample carrier |
| 3D-printed frame, lens cylinder, slide holder, Pi display stand | Fusion 360 (`.f3d` files in this repo), black filament to block stray light |
| Status LED and resistor | |

## Software
Python 3, OpenCV, NumPy, Picamera2 (libcamera). Code: [`sootsniffer.py`](sootsniffer.py)

```bash
sudo apt install -y python3-picamera2 python3-opencv python3-numpy
```

## How to use
1. Clean a slide with isopropyl alcohol so old dust isn't counted.
2. Expose it to the air you want to sample for a set time.
3. Add a coverslip and load it with the sampled side facing the lens.
4. Turn on the backlight and run `python3 sootsniffer.py`.
5. Open `http://localhost:8000` on the Pi, or `http://<PI_IP>:8000` from another device (`hostname -I` shows the IP).
6. Stop with Ctrl+C. Results are in `particle_log.csv` and `particle_images/`.

## How it works
1. The frame holds the slide at the lens's measured focal distance, so every sample sits in the same place and in focus.
2. Particles block the backlight and show up as dark spots.
3. Picamera2 captures 1280×720 frames at 10 fps with exposure locked at 1/30 s, so brightness stays constant between frames.
4. Each frame is converted to grayscale and blurred (5×5) to cut sensor noise.
5. A 51 px local-background estimate is subtracted from the frame. Comparing each pixel to its surroundings, rather than to a fixed value, keeps detection working when the backlight is uneven.
6. Spots more than 30 levels darker than their background become contours. Contours between 5 and 500 px² are counted. Smaller ones are treated as noise and larger ones as debris.

## Challenges and fixes
| Problem | Fix |
|---|---|
| Dark bands rolling across the feed | Suspected light flicker, but they appeared with a battery light and a second light source too. The cause was a smudge on the lens, magnified 100×. Cleaning it and locking the shutter time fixed most of it. |
| Camera not detected | Seat the ribbon fully in CAM/DISP 0 |
| Image out of focus | Lens was touching the slide. Designed the frame around the measured focal distance. |
| Low-power warning, camera dropouts | Switched to the official 5 V 5 A supply |
| Dust counted as particles | Clean every slide before sampling |

## Results
Detects and counts particles on sampled slides in real time. [TODO: add a sample count or a comparison against a reference measurement]

## Status
Working prototype. Next steps:
- Calibrate pixels to micrometers with a stage micrometer to report particle size
- Add a fan to pull air over the slide
- Classify particles (soot, pollen, fiber, dust) by size and shape, then with an ML model
- Live count-over-time graph on the web page
- Fully enclosed, slide-loading frame
