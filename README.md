# Super Frogger 16 (Android Landscape Standalone APK)

Offline 16-bit landscape arcade Frogger game for Android (**1-Player Solo** + **2-Player Pass & Play**), built with the exact same zero-dependency Android WebView + Gradle + GitHub Actions pipeline as Pub Darts Pro and Stunt Bike Rider.

## Features
- **True 16-Bit Transparent Pixel-Art Sprites:** Every frog pose (4-way idle & hop), pink lady frog passenger, sports car, sedan, van, bulldozer, logging truck, semi truck, river logs (short, medium, long, mossy, hollow gator-log), animated diving turtles, swimming alligator, median snake, river otter, 5 home cove states, bonus flies & glowing fireflies, multi-frame water splashes & ripples, and grassy bank tiles sliced cleanly as transparent RGBA PNGs.
- **Landscape Arcade Cabinet Layout:** Locked to `sensorLandscape` with full-height centered 16-bit playfield, left arcade HUD deck, and big chunky thumb-friendly D-Pad on the right (instantly swappable to left-handed mode!), plus swipe-anywhere controls on the playfield.
- **Kid-Friendly & Classic Modes:**
  - **Kid Mode:** 5 lives, gentle speed, generous 60-second timer, forgiving river landings.
  - **Arcade Mode:** Classic 3 lives, diving turtles, snakes, and lurking bay alligators.
  - **Turbo Mode:** Fast-paced arcade challenge from Stage 1.
- **2-Player Pass & Play:** Take turns with Grandpa vs Grandson with clear turn-handoff modals and separate stage progress & scores.
- **16-Bit Chiptune Audio & Android Haptics:** Synthesized Web Audio 16-bit hop boings, water splashes, horn-honk squishes, bonus chimes, home fanfares, stage-clear anthems, toggleable chiptune BGM, and native Android vibration feedback.

## Build the `.apk` on GitHub
1. Create a new empty repository on [github.com/new](https://github.com/new) (e.g. `super-frogger-android`).
2. Push this folder to `main`:
   ```bash
   git remote add origin https://github.com/pjjaad01/super-frogger-android.git
   git push -u origin main
   ```
3. Open **Actions → Build Super Frogger 16 APK → Artifacts** and download **`Super-Frogger-16-v1.0.apk`**.
4. Transfer to your Android phone/tablet and install!
