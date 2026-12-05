# Third-party notices and project provenance

The supplied ZIP contained an existing Git configuration whose `origin` remote was:

- https://github.com/sankardasnasd/Gesture-mouse-controll

The supplied README identifies the project as **Gesture Controlled Virtual Mouse**, points to the upstream project now available at:

- https://github.com/Viral-Doshi/Gesture-Controlled-Virtual-Mouse

and credits these collaborators:

- Viral Doshi
- Nishiket Bidawat
- Ankit Sharma
- Parth Sakariya

The public upstream repository displays a GNU GPL-3.0 license. The supplied archive also contains a GPL-3.0 `LICENSE` file, which is retained in this package. This package preserves the original license file and credits rather than replacing them with a claim of sole authorship.

The supplied ZIP was provided to the student team by an external academic project provider. The provider's identity and any provider-added contributions or separate restrictions have not been established. The GPL notice supports redistribution of material actually covered by that license, subject to its terms; it does not independently prove that every additional file, modification or media asset in the supplied ZIP is covered. The large demo media directory is therefore omitted from this compact package.

## Local packaging change

On 2026-12-05, the module-level startup at the bottom of `src/Gesture_Controller.py` was moved under `if __name__ == "__main__":`. This prevents the webcam loop from starting merely because `Proton.py` imports the module, while preserving direct execution of `Gesture_Controller.py`.
