# Abdul Fitness — Personal Fitness App

A mobile-first personal fitness app: daily calorie tracking, weekly training and meal schedule, real-human exercise form photos with animated demos, a clickable anatomical muscle map (tap a muscle, it fills yellow and lists its exercises), Sunday check-ins, and progress charts. Black + lime design with a living dot background. Works offline after the first load; all data stays on your phone.

## Run it on your iPhone (GitHub Pages)

1. Create a new **public** GitHub repository.
2. Upload **all files** from this package to the repository root: `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `.nojekyll`, `README.md`.
3. Go to **Settings → Pages**, choose **Deploy from a branch**, branch `main`, folder `/ (root)`, and save.
4. After 2–3 minutes open `https://<your-username>.github.io/<repo-name>/` in Safari.
5. Tap **Share → Add to Home Screen**, name it **Fitness**. The dumbbell icon appears on your home screen and the app works offline.

## Notes

- Logs are stored only in your phone browser. Use **Profile → Export** monthly for a backup; clearing browser data deletes logs without one.
- Moving data between copies: export JSON on one copy, import it on the other.
- General fitness guidance, not medical advice.
