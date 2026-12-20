# How to Convert MediaKit Units

HarmonyOS smart watch codelab about Media Kit time units: `AVMetadataExtractor` reports duration in milliseconds (as a string), while `AVImageGenerator.fetchFrameByTime` takes microseconds. The app reads the duration of a bundled video, picks 3 evenly spaced timestamps plus three edge cases (-500 ms, past the end, `NaN`), clamps them, converts ms to µs with a `MediaTime` helper, extracts the frames and shows them in a `Swiper`, followed by a page listing the failures. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 6.1.1(24), target and compatible (`build-profile.json5`) |
| Kits | Media Kit (`media`), Image Kit (`image.PixelMap`), Localization Kit (`resourceManager`), ArkUI (`display`), Ability Kit, Basic Services Kit, Performance Analysis Kit |
| Permissions | None |
| Third-party packages | None |
| Assets | `entry/src/main/resources/rawfile/sample.mp4` (about 7 MB) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/ThumbnailStripPage.ets` | Entry page (`main_pages.json`); loads the raw fd, runs the extraction, shows frames and failures; `VIDEO_FILE`, `FRAME_COUNT`, `INCLUDE_EDGE_CASES` constants |
| `entry/src/main/ets/common/VideoFrameExtractor.ets` | `MediaTime` (parse, `msToUs`, `usToMs`, clamp, spacing), `TimeValueError`, `VideoFrameExtractor`, report classes |
| `entry/src/main/resources/rawfile/sample.mp4` | Video used for extraction |

## How the conversion works

- `MediaTime.parseDurationMs` rejects missing, non-numeric or non-positive durations with a typed `TimeValueError`.
- `clampToPlayableMs` keeps requests inside `[0, duration - guard]`, guard = `min(100 ms, duration / 2)`; clamped frames show "adjusted from ...".
- `msToUs` rounds and refuses values beyond `Number.MAX_SAFE_INTEGER`; `NaN` fails here and lands on the failure page.
- `fetchWithFallback` tries `AV_IMAGE_QUERY_CLOSEST_SYNC`, then `AV_IMAGE_QUERY_PREVIOUS_SYNC` (except on error 401).
- Frames are decoded at 80% of the shorter screen side, 16:9. PixelMaps are released in `aboutToDisappear`; the extractor and generator are released in `finally` blocks. Keep both when changing the flow.
- The page checks `canIUse` for `SystemCapability.Multimedia.Media.AVMetadataExtractor` and `AVImageGenerator` first.

## Build and run

1. Open the repository root in DevEco Studio 6.1.1 or later (API 24).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- To use another video, put it in `rawfile/` and change `VIDEO_FILE`; keep large media out of new commits where possible.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
