# SERUST CASTING - Android (sender + Android TV receiver)
Open in Android Studio, sync, run on two devices on one Wi-Fi. TV opens as receiver automatically.
Pairing: scan QR (pins receiver identity) | pick device + PIN | IP + PIN. After the first pairing the receiver is saved (star) and reconnects without a PIN.
Stack: mDNS discovery -> TLS WebSocket signalling :8765 -> WebRTC (DTLS-SRTP). Device audio via AudioPlaybackCapture. Rotation resizes the stream. Auto-reconnect (10 x 3 s).
Built-in system casting button opens Android's Cast/Miracast screen.
Not built: DLNA, Google Cast SDK, AirPlay, iOS sender.
