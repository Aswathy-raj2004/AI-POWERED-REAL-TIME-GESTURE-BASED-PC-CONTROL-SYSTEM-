# Project file audit

| File/folder | Role based on source inspection | Handling |
|---|---|---|
| `src/Proton.py` | Voice assistant driver; starts Eel UI thread and listens for commands | Retained; run for integrated experience |
| `src/Gesture_Controller.py` | MediaPipe hand landmark recognition and PC controls | Retained; added `__main__` guard to avoid import-time webcam launch |
| `src/Gesture_Controller_Gloved.py` | Alternative glove/ArUco-marker controller | Retained as optional variant; needs OpenCV ArUco support and calibration assets |
| `src/gestures3.py` | Additional MediaPipe gesture controller implementation | Retained as alternate/reference implementation; not called by Proton in supplied code |
| `src/app.py` | Eel-based voice assistant web UI bridge | Retained; uses `src/web/` |
| `src/web/` | HTML, JavaScript, CSS and images for Eel UI | Retained |
| `src/calib_images/` | Checkerboard calibration images and YAML | Retained for glove-based variant |
| `requirements.txt` | Pinned Python dependencies | Retained unchanged |
| `LICENSE` | GPL v3 license text in supplied archive | Retained unchanged |
| `CODE_OF_CONDUCT.md` | Contribution guidelines | Retained unchanged |
| `src/tempCodeRunnerFile.py` | Partial editor-generated code fragment | Excluded |
| `.git/` | Existing repository metadata and old remote | Excluded; do not carry old history into new repo |
| `.idea/` and `__pycache__/` | IDE configuration and Python bytecode/cache | Excluded |
| `demo_media/` | Large GIF/screenshot demonstrations (~117 MiB) | Excluded from compact package |

## Important findings

1. The supplied README specifies Python 3.6–3.8.5 and specifically recommends Python 3.8.5. Python 3.11 was not established as compatible.
2. The supplied README says to uncomment the final two lines of `Gesture_Controller.py` for direct use, but in the supplied file those lines were already active. Since `Proton.py` imports this module, the webcam loop would start during import. The cleaned copy places startup under a `__main__` guard.
3. `Proton.py` is the integrated voice assistant entry point. `Gesture_Controller.py` is the direct gesture-controller entry point after the guard correction.
4. The source README describes Windows as the target platform. End-to-end runtime behavior has not been tested here.
5. The supplied `requirements.txt` does not list PyAudio or pywin32, although the source README separately instructs users to install them through Conda.
6. The supplied source documentation describes cursor movement, clicks, drag/drop, scrolling, volume and brightness. It does not substantiate the resume's zoom claim; verify before retaining that claim.
7. The code and documentation contain multiple contributors and upstream references. Do not present the codebase as independently authored.
