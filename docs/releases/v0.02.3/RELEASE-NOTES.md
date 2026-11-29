
# Prism Pop v0.02.3 — Release Notes

**Release Type:** Patch  
**Release Status:** Released  
**Previous Version:** v0.02.2  
**Release Version:** v0.02.3

---

## Overview

Prism Pop v0.02.3 introduces background music to the game.

The previous build contained no background soundtrack, leaving the main menu and gameplay silent.

This patch adds an original bundled instrumental track with automatic playback, looping, persistent music settings and Android audio-focus handling.

The release is narrowly scoped to background music.

---

## Added Features

### 1. Bundled Background Music

- Added an original instrumental Prism Pop soundtrack.
- Audio is bundled directly inside the Android application.
- Music works without an internet connection.
- Track duration: approximately 38.4 seconds.
- Format: OGG Vorbis.
- Sample rate: 44.1 kHz.
- Stereo audio.

### 2. Continuous Playback

Music plays across:

- Main menu.
- Level selection.
- Settings.
- Gameplay.

Screen navigation does not recreate the player or unnecessarily restart the soundtrack.

### 3. Automatic Looping

The background track loops continuously while playback is enabled and permitted.

### 4. Music Settings

Added the following settings:

- Background music ON/OFF.
- Adjustable music volume.
- Persistent settings.

Default configuration:

- Music enabled.
- Volume set to 55%.

### 5. Android Audio Handling

- Activity-scoped music controller.
- Android audio-focus requests.
- Transient interruption handling.
- Volume ducking when appropriate.
- Foreground/background lifecycle handling.
- Proper MediaPlayer release.

---

## Changed

- MainActivity now owns the background music controller.
- Application navigation receives the shared controller.
- Music settings are connected to persistent SharedPreferences.
- App lifecycle events control playback.
- Background music is managed independently of individual screens.

---

## Offline Support

The soundtrack is packaged with the application.

No external streaming service, account or network connection is required.

---

## Explicit Exclusions

The following are not included in this patch:

- Custom music importing.
- Custom sound-effect importing.
- Music assignment by individual screen.
- Per-event audio customization.
- Advanced audio mixing.
- Audio Studio.
- Community audio packs.

These remain future roadmap features.

---

## Compatibility

The patch preserves the existing Android application identity.

- Application ID: `com.prismpop.game`
- versionName: `0.02.3`
- versionCode: `5`

---

## Verification

The owner confirmed that the following six physical-device checks passed:

1. Automatic home-screen music playback.
2. Continuous playback during screen navigation.
3. Continuous looping.
4. Music toggle.
5. Volume persistence after restarting.
6. Pause and resume when switching applications.

---

## Release Summary

Prism Pop is no longer silent.

This patch establishes the first stage of the game's audio system. Advanced sound effects, audio customization and user-imported sound assets remain scheduled for future development.

**Status: Released and user-verified.**
