# Water Sort Advanced — GitHub project

## Features
- 100 generated puzzle levels with increasing color count
- Tap-to-pour rules, move counter, undo, hint, add tube, restart
- Coins, daily reward, level unlocking and local progress save
- Mobile-first layout, glass-style bottles, liquid colors and responsive UI
- PWA manifest and banner/rewarded-ad placeholders
- GitHub Pages ready

## GitHub Pages
1. Upload all project files and folders to the repository root (not the ZIP itself).
2. Open Settings → Pages.
3. Under Build and deployment select Deploy from a branch.
4. Select `main` and `/(root)`, then Save.
5. Open the Pages URL shown there.

## Important limitations
This is a polished 2D web puzzle with a 3D-inspired glass appearance, not a true 3D physics game. The 100 levels are procedurally generated, not hand-authored and independently certified. Ads are placeholders: real AdMob banner, interstitial and rewarded ads require a native Android wrapper, AdMob app/ad-unit IDs, consent/privacy setup and testing. This repository does not contain live ad IDs or Play Store signing credentials.

## APK
GitHub Pages hosts the web game. To publish an Android APK, wrap the web app using Capacitor or another Android WebView project, add the official Google Mobile Ads SDK and your own AdMob IDs, then build/sign the APK or AAB. Never put secret signing keys in public repository files.
