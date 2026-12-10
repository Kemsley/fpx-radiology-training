# FPX | Radiology training

A lightweight, browser-based teaching tool for radiology trainees and educators. Record an initial imaging judgment, reveal the clinical context, and review what changed and why.

## Key Features
* **Two-Stage Diagnostic Workflow:** Trainees evaluate an image blind first (`Normal variant`, `Uncertain`, or `Abnormal`), then unlock clinical history to reflect on whether and why their interpretation shifted.
* **Built-In Radiograph Viewer:** Includes brightness, contrast, grayscale inversion, zoom, and pan controls directly in the browser.
* **Case Authoring & Portable Files:** Educators can build custom teaching cases with embedded images and export them as self-contained `.json` files.
* **Zero Server Uploads:** Strict Content Security Policy (`default-src 'none'`) ensures all images, cases, and trainee responses stay strictly local to the user's browser unless exported manually.

## Usage
1. Open the hosted GitHub Pages link (or double-click `index.html` locally).
2. Click **Try sample case** to test the workflow, **Create teaching case** to author a new case, or **Open case file** to load a `.json` teaching case.
3. Export completed sessions as `.json` records for feedback and review.

*Disclaimer: Teaching preview only. Use fictional or approved de-identified images.*
