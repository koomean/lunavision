# LunaV project status

**LunaV 5.1.2 (build 14)** is the current research build for iPhone and requires iOS 27.0 or later. The source release was published on **24 December 2026** in Thailand.

## What changed in 5.1.2

- **Wait for focus.** When the camera has just restarted, LunaV waits for steady focus and gives LiDAR time to start. The wait is at least 1 second on LiDAR models and 0.5 seconds on others. After 2.5 seconds it takes the photo anyway. If the live view is already in focus, it takes the photo at once.
- **Retry LiDAR once.** If LiDAR returns too little data, the app takes one more photo by itself before it asks you to try again.
- **See the live view during a new photo.** The screen shows the camera instead of the previous photo and asks you to hold still.
- **Ask about distance again.** If LiDAR could not measure the photo you kept, asking again takes a new photo.

[Try the workflow in the web demo](demo.html) · [See how the app works](lunavision-architecture.html)

<!-- section:earlier-builds -->

## Earlier 5.x builds

- **5.1.1 (build 13), 24 December 2026.** Questions in Thai get short spoken sentences, and answers to common Thai counting questions include the counting word. Long photo descriptions keep the finished part. Distance answers and error messages use simpler words. [Release notes](https://github.com/koomean/visionassistant/releases/tag/v5.1.1-source)
- **5.1.0 (build 12), 24 December 2026.** The answer model starts loading while you are still speaking if memory allows. Finding an object processes the photo once. The model file is about 360 MiB smaller. [Release notes](https://github.com/koomean/visionassistant/releases/tag/v5.1.0-source)
- **5.0.0 (build 11), 23 December 2026.** Ask “Where is it?” after LunaV confirms an object in a photo. The iOS app uses Apple Dictation for voice questions and no longer includes WhisperKit. [Release notes](https://github.com/koomean/visionassistant/releases/tag/v5.0.0-source)

<!-- section:test-results -->

## Latest test results

On **24 December 2026**, the 5.1.2 tests ran on the **iPhone 17e and iPhone 18 Pro Simulators**. The source ZIP, with the model files added, also built as an unsigned Release app for iPhone.

| Test group | Passed | What it covered |
| --- | ---: | --- |
| Unit tests | **372/372** | App logic, including the new rules for waiting for focus and retrying LiDAR. |
| Interface tests | **25/26** | App screens and controls. One folding-display test was skipped, and none failed. |

The Simulator has no camera. For the focus and LiDAR fixes, these tests cover the waiting and retry rules, not the camera itself. The fixes have not been tested on a physical iPhone. Speed, memory use, battery life and distance accuracy on a phone are also pending for the 5.x builds.

<!-- section:releases -->

## Source releases

- **LunaV 5.1.2 (build 14).** Open the source in Xcode 27.1 or later. Follow the app README to prepare the models and configure signing. The model files are the same as in 5.1.1. [Release notes](https://github.com/koomean/visionassistant/releases/tag/v5.1.2-source) · [Source ZIP](https://github.com/koomean/visionassistant/releases/download/v5.1.2-source/LunaV-5.1.2-source.zip) · [SHA-256 checksum](https://github.com/koomean/visionassistant/releases/download/v5.1.2-source/SHA256SUMS.txt)
- **LunaV Lite 4.2.0 (build 9).** The separate edition for iPhone and iPad requires iOS or iPadOS 27.0 or later. [LunaV Lite](lite.html) · [Lite source release](https://github.com/koomean/visionassistant/releases/tag/v4.2.0-lite)
