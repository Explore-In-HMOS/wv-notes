# WVNotes (Voice Notes)

Smart wearable (HarmonyOS watch) voice memo recorder. A two-page `Swiper`: the first page is a record button inside a circular wave animation that follows the microphone level while recording; the second is an `ArcList` of saved notes labelled by their recording time. Tapping a note opens a sheet with a player. Recordings are AAC files in the app's `filesDir`; nothing leaves the device. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]`; `syscap.json` adds `SystemCapability.FileManagement.File.FileIO` |
| Language | ArkTS with ArkUI, Stage model, single page (`pages/Index`) with a `Swiper` and a `bindSheet` |
| SDK | Compatible HarmonyOS 5.0.2(14), target 5.1.0(18) (`build-profile.json5`) |
| Kits | Media Kit (`media.AVRecorder`, `media.AVPlayer`), Audio Kit (`audio.StreamUsage`), Core File Kit (`fileIo`), Ability Kit (`abilityAccessCtrl`), ArkUI (`ArcList`, Canvas) |
| Permissions | `ohos.permission.MICROPHONE` (`usedScene.when: inuse`, reason `$string:mic_reason`), requested at runtime |
| Tested on | Huawei Watch 5 (README) |
| Bundle | `com.hmosdemos.wearable.wv_notes` |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `@Entry`: `Swiper` of `RecorderPage` and `Notes`; requests the microphone, falls back to `requestPermissionOnSetting`, terminates if still denied |
| `entry/src/main/ets/service/Recorder.ets` | `AVRecorder`: AAC, 48 kHz, 2 channels, 100 kbps, MPEG-4 audio container, file `<timestamp>.mp3` in `filesDir`; `getDecibel` from max amplitude |
| `entry/src/main/ets/service/Player.ets` | `AVPlayer` from an `fd://` URL; prepare and play on state changes; `amplitudeUpdate` for the level |
| `entry/src/main/ets/service/Records.ets` | Lists every file in `filesDir`, sorted by name |
| `entry/src/main/ets/components/RecorderPage.ets` | Record/stop button; polls the level every 50 ms while recording |
| `entry/src/main/ets/components/Notes.ets` | Notes list, opens `PlayerPage` in a sheet |
| `entry/src/main/ets/components/PlayerPage.ets` | Play, pause, stop for the selected file |
| `entry/src/main/ets/components/CircularWaveAnimation.ets`, `viewmodel/CircularWaveVM.ets` | Canvas wave drawn around a circle from the level history |

## Gotchas

- The note list is every file in `filesDir`, and the label parses the timestamp from the file name. Do not write other files to `filesDir`.
- Both `Recorder.start` and `Player.init` close the file descriptor in `finally`, right after handing `fd://<n>` to the recorder or player.
- Files are named `.mp3` but contain AAC in an MPEG-4 audio container (`CFT_MPEG_4A`).
- There is no delete action for notes.
- Clear the level `setInterval` when recording stops; `RecorderPage` does this in the stop branch.

## Build and run

1. Open the repository root in DevEco Studio 5.0.2 or later and let it sync.
2. Signing: `signingConfigs` in `build-profile.json5` is empty. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch (recording needs a real microphone) and grant the microphone prompt. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Declare only the permissions the code uses; the microphone is the only one.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
