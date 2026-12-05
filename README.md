# AI-Powered Real-Time Gesture-Based PC Control System

An academic project exploring hands-free PC interaction through webcam-based hand gesture recognition and voice commands.

> **Project provenance:** This repository is a cleaned and documented academic copy of a supplied codebase. The supplied archive identifies the public repository [`sankardasnasd/Gesture-mouse-controll`](https://github.com/sankardasnasd/Gesture-mouse-controll) as its Git remote. Its README credits the original contributors and points to [`Viral-Doshi/Gesture-Controlled-Virtual-Mouse`](https://github.com/Viral-Doshi/Gesture-Controlled-Virtual-Mouse). This project should not be represented as independently authored from scratch. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and the included [LICENSE](LICENSE).

## Features described by the source project

- Webcam-based hand tracking using OpenCV and MediaPipe Hands
- Gesture-based cursor movement, left/right/double click, drag and drop
- Vertical and horizontal scrolling
- Volume and screen-brightness adjustment
- Proton voice assistant for launching/stopping gesture recognition, web search, location search, file navigation, date/time, copy/paste and voice commands
- Eel-based browser UI for the voice assistant

The feature list above follows the supplied source project's documentation; individual features have not all been re-tested in this cleaned package. The supplied source does **not** clearly document a zoom gesture, so zoom is not claimed here.

## Technology stack

Python, OpenCV, MediaPipe, PyAutoGUI, PyCaw, screen-brightness-control, SpeechRecognition, pyttsx3, pynput and Eel.

## Project structure

```text
AI-Gesture-Based-PC-Control/
├── README.md
├── LICENSE
├── CODE_OF_CONDUCT.md
├── requirements.txt
├── .gitignore
├── THIRD_PARTY_NOTICES.md
├── PROJECT_AUDIT.md
└── src/
    ├── Proton.py
    ├── Gesture_Controller.py
    ├── Gesture_Controller_Gloved.py
    ├── gestures3.py
    ├── app.py
    ├── calib_images/
    └── web/
```

The large `demo_media/` folder from the supplied archive is omitted from this compact package to keep the upload small. IDE settings, Python cache files, old Git metadata and `tempCodeRunnerFile.py` were also excluded.

## Python version and platform

The source README specifies **Python 3.6–3.8.5**, and the pinned MediaPipe version in `requirements.txt` is old. Python 3.11 compatibility has not been established. The source documentation describes Windows as the target platform. Use a separate Python 3.8.5 environment for initial reproduction; do not upgrade dependencies blindly.

## Setup (Windows / Anaconda)

From the repository root:

```bash
conda create -n gesture python=3.8.5
conda activate gesture
pip install -r requirements.txt
conda install pyaudio pywin32
```

If the combined Conda command cannot resolve both packages, install them separately using the appropriate Conda channel for your environment.

## Run

Open a terminal in the `src` directory.

**Voice assistant + gesture controller:**

```bash
python Proton.py
```

**Gesture controller only:**

```bash
python Gesture_Controller.py
```

The gesture controller has a `__main__` guard in this cleaned copy. This is a small packaging correction: the original supplied file started the webcam at import time, which would also happen when `Proton.py` imported it. The guard allows direct execution while preventing that import side effect.

`Gesture_Controller_Gloved.py` is an alternative glove/marker-based implementation and depends on calibration images and OpenCV ArUco functionality. It is not the default controller. `gestures3.py` is an additional MediaPipe-based implementation/variant and is not wired into the Proton launcher in the supplied code.

## Attribution and license

See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). The supplied archive includes a GNU GPL v3 license file. Preserve the license and upstream notices when redistributing covered code. Do not remove original author credits.

## Academic context

This project was completed as part of an academic curriculum with technical assistance from an external academic project provider. The academic work included studying the supplied implementation, understanding its components and workflow, and working with the application's functionality. The source code is not claimed as independently authored from scratch.

## Verification status

- Python files passed a static syntax parse during packaging.
- The application has **not** been run end-to-end in this environment.
- Webcam, microphone, Windows audio, brightness controls and GUI behavior require testing on a compatible Windows machine.
