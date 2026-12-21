# P2P Voice Call Application

Smart wearable (HarmonyOS watch) intercom that carries a two-way voice call between two watches on the same Wi-Fi network, without a server. One watch taps BECOME HOST and listens on a TCP port; the other enters the host's IP and port and taps JOIN CALL. After a short handshake both stream raw microphone audio to each other, with a call timer and an END CALL button. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`); hvigor `modelVersion` 6.0.0 |
| Kits | Network Kit (`socket` TCP server and client), Audio Kit (`AudioCapturer`, `AudioRenderer`), Connectivity Kit (`wifiManager`), Sensor Service Kit (`vibrator`), Ability Kit, ArkUI |
| Permissions | `ohos.permission.INTERNET`, `ohos.permission.VIBRATE`, `ohos.permission.MICROPHONE`, `ohos.permission.GET_NETWORK_INFO`, `ohos.permission.GET_WIFI_INFO` |
| Third-party packages | None |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Everything: UI, permissions, IP lookup, sockets, handshake, audio |
| `entry/src/main/resources/base/element/string.json` | UI text, status messages and the `ip_address` bind address |
| `entry/src/main/module.json5` | Device type and permissions |
| `entry/src/ohosTest/`, `entry/src/test/` | Template Hypium tests |

## Before it runs

| Placeholder | File | Value |
|---|---|---|
| `ip_address` ("Please enter default ip address") | `entry/src/main/resources/base/element/string.json` | Local bind address used by both the server and the client socket; `0.0.0.0` binds all interfaces |

- Two watches on the same Wi-Fi network, with device-to-device traffic allowed by the access point.
- Grant the microphone permission on both watches.

## How a call works

| Step | Detail |
|---|---|
| Listen | Starts at port 4567 and tries the next port when `listen` fails with error 2303199 |
| Knock | After connecting, the client sends 200 bytes starting with `0xCC` every 1.2 s |
| Reply | The host answers any message under 500 bytes with `0xAA 0xBB`; both sides then start the call |
| Audio | 16 kHz, mono, S16LE, uncompressed, voice communication source and usage |
| Buffering | Playback starts after 3 queued messages; the queue drops the oldest above 10; silence is written when it runs dry |

- Messages are told apart by size only: under 500 bytes is handshake, over 500 is audio. Keep control messages small, or add framing.
- TCP does not preserve message boundaries, so a received message is not guaranteed to match one captured buffer.
- The waiting screen shows neither the IP nor the port. Note the IP first; if 4567 was taken, the joining watch needs the higher port.
- `stopCall()` closes the active socket but not `tcpServer`.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later (`modelVersion` 6.0.0); the first sync runs `ohpm install`.
2. Set `ip_address` as above.
3. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
4. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
5. Install on both watches. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first.
- Audio is sent unencrypted; do not present the sample as a secure call.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
