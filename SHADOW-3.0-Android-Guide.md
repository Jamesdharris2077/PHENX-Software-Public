# SHADOW Command 3.0 Android Public

An experimental Android adaptation of the [SHADOW 3.0 desktop release](SHADOW-3.0-Guide.txt). The public build substitutes public security resources for private owner-only links. It has a separate Android application ID, so it does not overwrite personal SHADOW or the earlier APK.

## Install

- Download [the signed APK](SHADOW-Command-3.0-Android-Public.apk). It targets Android 15, requires Android 9 or newer and a 64-bit ARM device.
- Open the APK in Android. Review the installation prompt and permissions. It is not a Google Play release.
- Open SHADOW 3.0 Public and choose **Set up offline AI** once. The model is a checksum-verified 271 MB download. Wi-Fi and at least 600 MiB free space are recommended.
- The included local assistant uses llama.cpp b13792 and the SmolLM2-360M-Instruct Q4_K_M model after setup. It is small and experimental; check its answers. General chat, model inference, voice and installation have not been tested on physical Android hardware.
- On-device speech recognition requires Android 12+ with the on-device recognizer available. Speech output requires an installed offline English voice. Microphone access is requested only on demand.

## Privacy and capabilities

Local drafts, storage, memory, battery and network readings; no remote terminal or background listening. Android restricts system CPU metrics, so unavailable readings remain blank. The app does not schedule deletion or clear personal files; its cache tool only clears SHADOW temporary files. The internet permission is used for the explicit model download; external web shortcuts open separately. No prompt is sent to a server by local chat. Small-model responses can be wrong; no authority or guaranteed security.

The APK includes [llama.cpp](https://github.com/ggml-org/llama.cpp/releases/tag/b13792) (MIT license included), with ARM64 runtime binaries stripped of debug symbols. The [model](https://huggingface.co/bartowski/SmolLM2-360M-Instruct-GGUF) is fetched separately with SHA-256 validation and retains its upstream terms. The owner-specific private dashboard link is not included. This Android APK is separate from the original source snapshots and APK archives in this repository; third-party notices are retained.

APK SHA-256: `cd9f427b3ed550b81f45b57fff81a3ad63798428d6c41432c1578bef2926c95c`
