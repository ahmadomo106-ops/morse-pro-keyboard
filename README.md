# MORSE PRO KEYBOARD

Android IME keyboard for inserting Arabic Morse text and decoding Morse text copied to the clipboard.

## Build APK with GitHub Actions
1. Upload the complete contents of this folder to the root of a GitHub repository on branch `main`.
2. Open the repository's **Actions** tab.
3. Run **Build Android APK** (or push to `main` and wait for the workflow).
4. Open the completed workflow run and download the `MORSE-PRO-KEYBOARD-APK` artifact.

## Features
- Arabic text to Morse conversion using the mapping in `MorseCodec.kt`.
- Decode copied Morse text when the user taps **فك منسوخ**.
- No Firebase, database, account, or network permission is used by the app.
- The keyboard only reads clipboard contents after the user explicitly taps the decode button.

## Important
This is the initial source package. The APK must still be built and tested on a device. Verify the Arabic Morse mapping against the MORSE PRO website before release.
