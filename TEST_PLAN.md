# SERUST CASTING - real-device test plan (record PASS/FAIL + notes per cell)

Status legend: NOT RUN until you fill it in. Nothing below has been verified on hardware yet.

## Matrix (sender -> receiver)
| Sender \ Receiver | Android TV (Sony/TCL/Xiaomi) | Google TV / Chromecast w/ GTV | Fire TV | Android TV box | Windows 10/11 | Tablet |
|---|---|---|---|---|---|---|
| Android 10 phone | | | | | | |
| Android 12 phone | | | | | | |
| Android 14/15 phone | | | | | | |
| Tablet | | | | | | |
Not installable (no Android APK support, cannot be receivers): Samsung Tizen, LG webOS, Roku, Apple TV. Use system Cast/Miracast/AirPlay.

## Test cases per cell
1. Discovery: receiver appears in list < 10 s. QR scan pairs. PIN pairing works. Wrong PIN rejected.
2. Mirror: home screen, a game, a website, a presentation. Note latency (film a stopwatch on phone + TV; target < 300 ms).
3. Video: play local MP4 + YouTube on phone while mirrored. Check smoothness at 30 FPS, no tearing, A/V sync (clap test).
4. Sound: media audio reaches TV; mute/volume on TV; audio from a game; DRM app (Netflix) is expected black/silent.
5. Rotation: portrait <-> landscape x5, no freeze, TV re-fits.
6. Resilience: toggle phone Wi-Fi 5 s (auto-reconnect), switch 2.4 <-> 5 GHz, move away from router, lock/unlock phone, incoming call.
7. Trust: second pairing uses star entry w/o PIN. Forget works. Receiver restart -> still trusted.
8. Security: 5 wrong PINs lock for 60 s. Different cert (reinstall receiver) triggers "identity changed" on pinned device.
9. Soak: 30 min mirror, watch heat, memory, dropped frames.
10. Stop: notification "Stop sharing" ends session on both sides; receiver returns to PIN screen.

## Automated (already run, desktop only)
`cd serust-casting-windows && npm install && npm test` -> 15 protocol checks against the real receiver code (TLS identity, PIN/token auth, busy, lockout, offer/answer/ICE).
