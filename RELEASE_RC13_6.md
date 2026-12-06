# RC13.6 — CSP-safe Vosk

- RC13.5 bundled Embind runtime generation (`new Function`, `new_(Function, ...)`) incompatible with the existing CSP. Confirmed statically; actual user device cause not confirmed from the screenshot alone.
- Replaced three runtime JS-generation routines with ordinary closures; kept CSP unchanged. New `vosk-local.js` is pinned by SRI, original model parts remain identical.
- Verified model archive is passed to the worker in memory. Removed worker dependency on synthetic PWA URL and duplicate IDBFS writes. Model archive remains in verified Cache Storage; RAM is required each startup. Microphone and GUARD restrictions unchanged.
- Node VM test with runtime string generation disabled, actual WASM and all three original model parts: load returned true, recognizer generated a final text from synthesized Russian audio. All network fetches blocked in test. The test phrase was imperfectly recognized; no quality claim. Browser test blocked by administrator (ERR_BLOCKED_BY_ADMINISTRATOR), real Yandex Browser and microphone not tested.
- HTML and SW and patched library passed node --check. Release still for closed testing. Modified library notice is included; independent license review remains outstanding.

## Quick update
Unpack QUICK_FIX and upload files to repository root, not the ZIP. Keep the existing model parts and legal notices. `vosk-local.js` can be in root or `voice/`. Close all tabs/PWA windows after Pages deploy. Reopen, verify RC13.6, press Check model / Prepare voice. If error, copy new diagnostic text. Do not clear browser data.
