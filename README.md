# Names Not Released

Browser adaptation of the interactive artwork. Camera frames are processed on-device; the external CDN and model host supply the detector software/model. No analytics, uploads or recording are implemented. Counts are per session and track detections, not verified unique people. Weather and news are fictional.

## Publish on GitHub Pages
1. Sign in to GitHub and create a public repository named `names-not-released`.
2. Upload index.html and script.js to the repository root (README.md optional).
3. In Settings > Pages, choose Deploy from a branch, main, /(root), Save.
4. Open the HTTPS URL GitHub displays. Allow camera permission when entering.

## Local test
Run `python3 -m http.server 8000` inside this folder and open http://localhost:8000 in a modern browser. Do not double-click index.html. Internet access is required to load the detector dependencies. Use Chrome or Edge for initial testing. Press Exit or Q to stop the camera. Fullscreen support varies by browser.

This adaptation has been syntax checked but not tested with a live webcam in the authoring environment. Face tracking is approximate; it is not face recognition. The visuals are recreated in Canvas rather than pixel-identical to OpenCV.
