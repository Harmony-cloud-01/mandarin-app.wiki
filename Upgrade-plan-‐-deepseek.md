[ ] 0.1  Create branch feat/open-source-rural
    [ ] 0.2  Delete vercel.json, .vercel, all @vercel/* deps in package.json
    [ ] 0.3  Add base: '/mandarin-app/' to vite.config.ts

Phase 1 – GitHub Pages CI (no Vercel)

    [ ] 1.1  Add .github/workflows/gh-pages.yml (template from peaceiris/actions-gh-pages)
    [ ] 1.2  Push branch → confirm site at harmony-cloud-01.github.io/mandarin-app

Phase 2 – Offline & rural guards (≤ 10 min)

    [ ] 2.1  src/utils/offline.ts → export isOffline()
    [ ] 2.2  TonePlayer.tsx → if (isOffline() && !audioExists) toast(...)
    [ ] 2.3  src/utils/device.ts → export lowRam = navigator.deviceMemory < 2
    [ ] 2.4  ToneVisualizer.tsx → render <SimpleToneStrip/> when lowRam

Phase 3 – Consent & shadow-recording hooks (optional but tiny)

    [ ] 3.1  src/stores/consent.ts → setConsent() / getConsent() (localStorage)
    [ ] 3.2  TonePlayer.tsx → if getConsent() → start silent getUserMedia analyser

Phase 4 – Voice data pipeline

    [ ] 4.1  Download KeSpeech & AISHELL-3 mirrors (links listed earlier)
    [ ] 4.2  Run scripts/filter_rural.py → rural_speakers.csv
    [ ] 4.3  Convert to 16 kHz / 32 kbps MP3 → drop into /public/audio/<dialect>/
    [ ] 4.4  Generate public/lessons.json with dialectCode field

Phase 5 – New dialects

    [ ] 5.1  Append extraDialects[] to src/data/dialects.ts (codes + names above)
    [ ] 5.2  Re-build → verify dropdown shows new dialects

Phase 6 – Capacitor Android bundle

    [ ] 6.1  npm i -D @capacitor/core @capacitor/cli @capacitor/android
    [ ] 6.2  npx cap init "Harmony Mandarin" "org.harmony.mandarin"
    [ ] 6.3  npx cap add android
    [ ] 6.4  Copy /public → android/app/src/main/assets/public
    [ ] 6.5  npx cap build android → test APK on low-end phone (≤ 2 GB RAM)

Phase 7 – Merge & tag

    [ ] 7.1  All green tests / lint
    [ ] 7.2  Merge feat/open-source-rural → main
    [ ] 7.3  Git tag v1.0-rural and push
