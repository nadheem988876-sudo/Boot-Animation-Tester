# Boot Animation Tester

Preview an Android `bootanimation.zip` or a Samsung `.qmg` boot animation on your screen exactly like a phone plays it at boot, with no flashing and no rebooting.

![](N988876.jpg)

## Download

Get the APK from the [Releases page](../../releases/latest).

- Needs Android 5.0 or newer.
- No permissions and no internet access.
- About 4.5 MB. It carries native code for arm64-v8a, armeabi-v7a, x86 and x86_64.
- Installs over older versions (same package name and signing key).

Version 4.0 is a native app written in Rust. Earlier versions were this web page running inside an app. See the release notes for everything that changed.

## Why this exists

Most boot animation previewers get stuck on a looping part, because they wait for a boot that never finishes. This one simulates a **20-second boot**, so looping parts finish and the animation ends the way it does on a real phone.

## Features

- Reads `desc.txt` and plays the parts and loops in order
- Uses the frame rate from the file and doesn't skip frames
- Plays Samsung `.qmg` animations: pick the intro and the loop. They are paired by their frames, not by file names
- Plays the boot sound from `audio.wav` in a part folder, in the preview and in the recording
- Portrait animations (e.g. 720x1280) are shown in a phone-shaped frame
- Landscape and square animations (e.g. 1920x1080) are shown in a box-shaped frame
- Stretches pictures to the size in desc.txt, like Android does
- Fullscreen mode with a restart button (top left) and an exit button (top right)
- Open with from a file manager works for `.zip` and `.qmg` files
- **Record**: plays the whole boot and saves it as an H.264 MP4. The file is named `<name>_recording_<date>-<time>.mp4`
  - App: records at the largest size your phone can encode and play back. On Android 10 and newer it goes to your Download folder; on Android 5 to 9 the app asks where to save
  - Web: records at up to 1080p (1920x1080 or 1080x1920) and never scales up
- **Save as zip**: turns a `.qmg` into a `bootanimation.zip` of PNG frames with a `desc.txt`, named `<name>_bootanimation_<date>-<time>.zip`

**Tip:** install the app on the phone you are making the boot animation for. Recording uses that phone's own video encoder, so the size of the video depends on the phone.

## Privacy

Everything runs on your device. Your files are read locally and are never uploaded anywhere. The app asks for no permissions.

## Usage

1. Install the APK.
2. Open the app and choose your `bootanimation.zip` or `.qmg`.
3. Watch it play, or tap Record to save a video, or Save as zip to export a `.qmg`.

## Don't want to install an app?

You can use it right in your browser instead, no installation needed:

**[Open the web version](https://nadheem988876-sudo.github.io/Boot-Animation-Tester/)**

Prefer to check the code first? The whole web version is a single file, [`index.html`](index.html), and you can read exactly what it does. The `.qmg` decoder in it is a small WebAssembly module written in Rust, with a JavaScript fallback. Your files are processed locally in your browser and are never uploaded.

## Feedback

Found a bug or have an idea? Open an [issue](../../issues).

## License

MIT
