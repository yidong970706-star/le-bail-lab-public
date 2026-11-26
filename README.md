# T&T Le Bail Lab — web edition

Lattice parameters from a powder X-ray diffraction pattern by Le Bail fitting, in the browser.

**Open the program: https://yidong970706-star.github.io/le-bail-lab-public/**

Load a measured pattern (XY, XYE, CSV, XRDML), give the structure as a CIF or as a space group and an
approximate unit cell, and press **Run automatically**. The background, the starting cell, the order in
which parameters are released and the test for convergence are handled by the program. **Load example**
shows a complete fit on a synthetic pattern.

- The calculation runs in your browser. Your measurement is not uploaded anywhere.
- It does Le Bail fitting of one phase at constant wavelength. It is not a Rietveld program and gives no phase fractions.
- This is a research preview. Inspect every fit before relying on its numbers; the **Diagnostics** tab says
  what the program is unsure about.

This repository holds the built files of the web edition only. Feedback and patterns on which it fails are
very welcome: please open an issue.

Third-party components and their licences are listed in `licenses/NOTICE.txt`.
