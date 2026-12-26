# SyncBeat — Project Constitution (`AGENTS.md`)

This document defines the strict architectural, state-management, audio, and native-bridge rules for **SyncBeat**. All code changes must adhere to these rules.

## 1. Architecture: Clean Architecture
Organize `lib/` into three strict layers per feature (and shared core):
- **`presentation/`**: Flutter UI widgets, screens, and Riverpod providers/controllers. No direct data-source or platform-channel calls.
- **`domain/`**: Pure Dart entities, repository interfaces (abstract classes), and use cases. Zero Flutter/UI or external package dependencies where possible.
- **`data/`**: Repository implementations, remote/local data sources, DTOs/models, and platform `MethodChannel` wrappers.

## 2. State Management: Riverpod
- Use **Riverpod** (`flutter_riverpod` / `riverpod_annotation`) for all application and feature state.
- Do not introduce `Provider`, `Bloc`, `GetX`, or `setState` for shared/business state.

## 3. Daily Music Playback
- Use **`just_audio`** + **`audio_service`** for standard everyday music playback, background audio, media notifications, and lock-screen controls.
- Keep everyday playback decoupled from synchronized party-mode playback.

## 4. Native Bridges (`MethodChannel`) for Party Sync
- Implement low-latency synchronization and scheduled playback via native **Kotlin** (Android) and **Swift** (iOS) `MethodChannel` bridges—never pure-Dart timers for frame/millisecond-accurate sync:
  - **Local HTTP File Server + mDNS Discovery**: Serve the host's selected audio file over an offline Wi-Fi hotspot.
  - **UDP Clock-Offset Handshake**: Exchange 10 ping packets to compute each device's millisecond offset ($\Delta t$).
  - **Scheduled Playback & Drift Correction**: Trigger ExoPlayer/Oboe (Android) and `AVAudioPlayer.play(atTime:)` (iOS) at a future timestamp ($T + 1500\text{ ms}$) with $\pm 0.5\%$ speed nudges.
  - **Bluetooth Speaker Detection & Chirp Calibration**: Expand manual nudge slider to $\pm 250\text{ ms}$ when Bluetooth speakers are connected and measure acoustic chirp delay via the microphone.

## 5. Build & Verification Rules
- Run `flutter analyze` (or check Dart & Flutter MCP) after edits and resolve all warnings/errors.
- Build feature-by-feature; do not implement multiple native sync modules in a single pass.
