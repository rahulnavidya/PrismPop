# Prism Pop 💎

**An offline-first Android match-3 puzzle game built with Kotlin and Jetpack Compose.**

Prism Pop is an original jewel-matching game project focused on satisfying match-3 gameplay, expressive presentation, and deep player customization. The project is being developed in small, testable releases: first establish a reliable game, then expand its gameplay systems, visual tools, and community features.

> **Project status:** Early development / playable prototype. The current source package is **v0.02.3**. This is not a finished or production-ready game.

## Current release: v0.02.3

Patch **v0.02.3** adds bundled background music. It is a maintenance-sized patch, not a broad gameplay feature update.

- Original instrumental background music bundled locally as an OGG resource.
- Music plays across the home screen, level selection, settings, and gameplay.
- One Activity-scoped player is reused while navigating, so changing screens does not restart the track.
- Music loops and works offline; no streaming service or network connection is required.
- Music can be switched on or off in Settings.
- Music volume is adjustable and saved between launches. The default is 55%.
- Android foreground/background and audio-focus events are handled; the player is released with the Activity.

The soundtrack is stored at `app/src/main/res/raw/prism_pop_theme.ogg` inside the source project.

## Current gameplay and app features

The current playable build includes:

- An 8 × 8 match-3 board with six jewel types.
- Swipe-to-swap and tap-two-adjacent-jewels controls.
- Matches of three or more jewels.
- Gravity, refill, and cascading matches.
- Score, move-count, and level-target HUD.
- A campaign/level-selection flow with 24 level slots currently exposed.
- Level completion, failure, replay, restart, pause, and progression flows.
- Automatic reshuffling when the board has no legal move.
- A home screen, how-to-play information, and Settings screen.
- Four selectable Android launcher icon designs: Classic Prism, Aurora, Citrus Burst, and Arcade.
- Saved local preferences for music, volume, selected launcher icon, and campaign progress.
- Offline-first core play; no account or network connection is required for the current game loop.

The current campaign is an early framework. The presence of 24 level slots does **not** mean 24 individually handcrafted, content-rich levels are complete yet.

## Technology stack

| Component | Current configuration |
|---|---|
| Language | Kotlin 2.0.21 |
| UI | Jetpack Compose + Material 3 |
| Android Gradle Plugin | 8.7.3 |
| Gradle | 8.9 |
| JDK | 17 |
| Compile SDK | Android 35 |
| Target SDK | Android 35 |
| Minimum SDK | Android 26 (Android 8.0) |
| Application ID | `com.prismpop.game` |

## Build an APK with GitHub Actions

The repository is currently organised so the project source is uploaded as a ZIP and GitHub Actions extracts and builds it. **You do not need Android Studio or a local Android build environment to use this workflow.**

### Files expected at the repository root

```text
PrismPop/
├── .github/
│   └── workflows/
│       └── android.yml
├── PrismPop-Prototype-0.02.3.zip
├── README.md
└── ROADMAP.md                 # add the master roadmap here
```

The source ZIP contains the Gradle project under `PrismPop_Prototype/`.

### Run the workflow

1. Upload `PrismPop-Prototype-0.02.3.zip` to the repository root.
2. Save the matching workflow as `.github/workflows/android.yml`.
3. Open the repository's **Actions** tab.
4. Select **Build Prism Pop Android APK**.
5. Choose **Run workflow** (or push a change to the ZIP/workflow paths).
6. Open the completed workflow run and download the artifact named `Prism-Pop-Debug-APK-v0.02.3`.
7. Extract the downloaded artifact ZIP to obtain `app-debug.apk`, then install it on an Android device.

The workflow runs the app's debug unit tests and builds the debug APK. The workflow is configured for the exact source archive filename above; update the workflow when the source archive name changes.

### Local build (optional)

The source project does not currently include a Gradle Wrapper. A local build therefore requires JDK 17, Gradle 8.9, and Android SDK platform/build tools for API 35 to be installed and configured. From the extracted `PrismPop_Prototype/` directory, run:

```bash
gradle --no-daemon :app:testDebugUnitTest :app:assembleDebug
```

The debug APK is produced at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

## Repository and source layout

The ZIP source package is organised approximately as follows:

```text
PrismPop_Prototype/
├── app/
│   └── src/
│       ├── main/
│       │   ├── java/com/prismpop/game/
│       │   │   ├── audio/       # Background music controller
│       │   │   ├── game/        # Match-3 engine
│       │   │   ├── ui/          # Compose app, screens, and components
│       │   │   └── LauncherIconController.kt
│       │   ├── res/             # Android resources, icons, and soundtrack
│       │   └── AndroidManifest.xml
│       └── test/                # Match-3 engine unit tests
├── Audio/                       # Audio notes
├── Branding/                    # Editable vector artwork and previews
├── app/build.gradle.kts
├── build.gradle.kts
└── settings.gradle.kts
```

## Versioning

Prism Pop uses the pre-1.0 format **`v0.MM.PATCH`**, with a two-digit milestone field (`MM`).

- `v0.02.3` — current music patch.
- `v0.03.0`, `v0.04.0`, … — planned feature milestones.
- `v0.MM.1`, `v0.MM.2`, … — patch/fix releases within a milestone.
- `v1.0.0` — the first full release, after its quality and release gates are met.

A patch release should remain focused on fixes or narrowly scoped maintenance work. Feature milestones should have their own implementation specification, tests, and acceptance criteria.

## Roadmap

The full feature plan lives in **[ROADMAP.md](ROADMAP.md)**. It covers the planned gameplay and campaign systems, game modes, level tools, theme and style architecture, typography, gem and background design, animation and effects, audio customization, layout editing, JSON import/export, the Design Lab, accessibility, localization, optional online services, and community content.

The roadmap is an evolving plan, not a promise that every aspirational content target is already implemented. Work should be released only when each milestone's scope and acceptance criteria are met.

## Not implemented yet

The following are future roadmap work, not features of the current v0.02.3 build:

- Special gems, power-ups, obstacles, boss encounters, and advanced board mechanics.
- A large handcrafted campaign, procedural level generation, and a full level editor.
- Endless, Zen, time-attack, survival, and other expanded game modes.
- Gameplay sound effects and the full Audio Studio, including custom audio import and per-event sound assignment.
- Hundreds of complete themes and styles, custom font import (TTF/OTF), and advanced typography controls.
- Full animation/transition authoring, particle customization, and a visual layout editor.
- JSON-based theme, style, layout, animation, sound, preset, and level import/export packs.
- Community theme sharing, online leaderboards, friends, events, accounts, and cloud sync.

These systems are intentionally staged so that the core game and its underlying architecture can be made reliable before the customization and online platform grows around them.

## Project principles

- **Real functionality, not checkbox features.** A setting or customization option must produce the behaviour it promises.
- **Offline-first gameplay.** The core puzzle experience should remain playable without a connection.
- **Modular architecture.** Keep the game engine, presentation, audio, persistence, customization, and future online systems separable.
- **Safe imports.** Future user-provided themes and content must be validated and restricted to supported data/assets; imported JSON must never execute arbitrary code.
- **Accessibility and player control.** Reduced-motion, audio controls, readable interfaces, and device adaptation are part of product quality.
- **Quality before feature count.** Each release must be tested against its stated scope.

## Reporting a bug or suggesting a feature

When reporting a problem, include:

- Prism Pop version (for example, `v0.02.3`).
- Android version and device model.
- Steps to reproduce the issue.
- What you expected and what actually happened.
- Screenshots or a short screen recording, when useful.

For feature proposals, describe the player problem or experience the feature should improve. New ideas should be reviewed against the master roadmap before being assigned to a release.

## License

No open-source license has been declared for this project yet. Unless and until a `LICENSE` file is added, do not assume that the code, artwork, or audio may be reused, modified, or redistributed under an open-source license.
