
# Prism Pop — Technical Architecture

This directory documents the technical architecture of Prism Pop.

Its purpose is to explain how major game systems are structured, how they communicate and how new functionality should be integrated.

Architecture documentation must describe the actual implementation separately from proposed future architecture.

---

## 1. Current Application Architecture

Prism Pop currently uses:

- Kotlin.
- Jetpack Compose.
- Material 3.
- Android SDK.
- Gradle.
- Android MediaPlayer.
- SharedPreferences for local settings.

The current implementation is an early-stage application and will evolve as the game grows.

## 2. Existing Source Components

| Component | Responsibility |
|---|---|
| `MainActivity.kt` | Android Activity and application lifecycle |
| `Match3Engine.kt` | Board generation, matching, swapping and refill |
| `GameScreen.kt` | Gameplay screen and round orchestration |
| `GemArt.kt` | Jewel appearance |
| `PrismBackground.kt` | Background presentation |
| `HomeScreens.kt` | Home, levels and settings screens |
| `PrismPopApp.kt` | Screen routing and application state |
| `BackgroundMusicController.kt` | Background audio playback |
| `LauncherIconController.kt` | Launcher icon selection |

## 3. Planned Architecture Documents

The following documents will be added as the corresponding systems are designed.

| Document | Subject |
|---|---|
| `GAME-ARCHITECTURE.md` | Overall game architecture |
| `BOARD-ENGINE.md` | Board model and matching rules |
| `ANIMATION-ARCHITECTURE.md` | Animation sequencing and timing |
| `RENDERING-ARCHITECTURE.md` | Board and gem rendering |
| `AUDIO-ARCHITECTURE.md` | Music and sound-effect system |
| `CUSTOMIZATION-ARCHITECTURE.md` | Themes, styles and customization |
| `THEME-FORMAT.md` | Theme definition and compatibility |
| `PERSISTENCE-ARCHITECTURE.md` | Save data and settings |
| `ONLINE-SERVICES-ARCHITECTURE.md` | Future online integration |

## 4. Architectural Principles

### Separation of Responsibilities

Game rules should not be inseparably coupled to the UI.

Rendering must not determine whether a match is valid.

Audio playback must not depend on individual screen lifetimes.

Customization must not alter underlying gameplay rules unless an explicitly supported gameplay modifier is introduced.

### Modular Design

Systems should have clearly defined responsibilities and interfaces.

New systems should not require unnecessary rewrites of unrelated components.

### Offline First

Core gameplay and local customization must work without a network connection.

Online functionality will remain optional.

### Safe Importing

Imported JSON and asset packs must be validated.

Imported configuration files are data and must never execute arbitrary code.

### Testing

Core game rules should be testable independently of UI rendering.

Each major subsystem should have its own appropriate tests.

---

## 5. Architecture Status

Architecture documentation will distinguish:

- Implemented.
- Partially implemented.
- Proposed.
- Planned.
- Deferred.

A proposed architecture must never be presented as an existing implemented system.

---

## 6. Change Management

Major architectural decisions must be documented.

Unnecessary architectural complexity should be avoided.

A system should only be separated when the separation improves maintainability, testability, extensibility or performance.
