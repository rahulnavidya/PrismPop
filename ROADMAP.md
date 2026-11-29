RISM POP — MASTER PRODUCT ROADMAP
Document type: Product vision, scope register and release plan
Roadmap baseline: v0.02.2 (the build previously labelled v0.2.02)
Next patch release: v0.02.3 — Background Music & Silence Removal
Next planned feature milestone: v0.03.0 — Core Feel & Board Polish
Target first full release: v1.0.0
Planned feature milestones: 29 (v0.03.0 through v0.30.0, then v1.0.0), plus the immediate v0.02.3 patch
Status: Planning baseline — scope may be refined through explicit decisions, not silently dropped.
1. Product vision
Prism Pop is an offline-first, premium-feeling match-3 puzzle game built around two equally important pillars:
1. Excellent gameplay: responsive controls, readable boards, satisfying jewel interactions, strategic level design, meaningful progression and several replayable game modes.
2. Deep, genuine customization: players can meaningfully change the game's visual identity, interface layout, typography, gems, animations, sounds, effects and complete presentation profiles — and can share those configurations safely.
The ambition is not to ship a Candy Crush clone or a settings screen with hundreds of superficial toggles. Prism Pop should develop its own identity and become a game whose presentation can be transformed substantially by its players.
Product principles
- Gameplay before feature count. A small number of polished features beats a large number of broken or cosmetic ones.
- No fake customization. Every visible setting must affect a real supported property. Every theme must have a recognizably distinct identity.
- Offline-first. The core game, campaign progress and local customization must work without an account or network connection.
- Modular architecture. Game rules, rendering, animation, levels, audio, themes, layouts, persistence and online services must be separated.
- User control. Customization should support profiles, preview, undo/redo, reset and selective application.
- Safe user content. Imported configurations and asset packs must be validated and sandboxed. JSON is data, never executable code.
- Accessibility is part of quality. Reduced motion, readable contrast, scalable text, optional haptics and usable controls must be considered from the beginning.
- Quality gates matter. A milestone is not complete merely because it compiles. Its acceptance criteria must pass.
2. Current baseline and version policy
Current baseline: v0.02.2
The current prototype has a working match-3 loop, level screens, score/move/goal presentation, jewel assets, pause/navigation work from earlier iterations, level progression and selectable launcher icon artwork. The recent board-animation defect involving new jewels/cascades was addressed in v0.02.2 and the user confirmed that build works.

This is still an early prototype, not a production-ready game. The roadmap therefore treats the current implementation as a baseline to stabilize and progressively replace where needed. Existing code should be preserved when it is correct, not protected at the expense of a sound architecture.
Version numbering
The pre-1.0 version format is v0.MM.PATCH, where MM is always two digits. This creates a clear sequence of feature milestones (03 through 30) and leaves room to insert additional milestones without renaming the existing roadmap.
- v0.02.2 — current working baseline (previously labelled v0.2.02 in the prototype artifacts).
- v0.02.3 — the next patch release, narrowly scoped to adding background music and removing the game's current silence.
- v0.03.0, v0.04.0 … v0.30.0 — planned feature milestones. The two-digit minor field is intentional.
- v0.MM.1, v0.MM.2, etc. — patch/fix releases for a given milestone. Patch releases do not increment the feature-milestone count.
- v1.0.0 — first full release after the release gates pass.
Planning count: 28 pre-1.0 feature milestones (v0.03.0–`v0.30.0`) plus v1.0.0 = 29 feature milestones. The immediate v0.02.3 music patch is an additional release target, so there are 30 currently planned release targets from the v0.02.2 baseline through v1.0.0, excluding any further bug-fix patches. This is a planning structure, not a promise that every milestone will take the same amount of time.
3. Product architecture — systems that the roadmap builds
The game should evolve toward clearly separated modules. Exact package names can change during implementation, but responsibilities should remain distinct.
System	Responsibility
Game Core	Board state, swaps, matches, gravity, cascades, scoring, move rules and deterministic rules logic.
Board Renderer	Drawing gems, tiles, board frame, selection and board-level visual states.
Animation Runtime	Timelines, transitions, easing, sequencing, cancellation, synchronization and reduced-motion behavior.
Effects Runtime	Particles, trails, glow, bursts, screen shake and other visual effects.
Level Engine	Level definitions, objectives, move/time limits, blockers, goals, win/loss rules and validation.
Campaign & Progression	World map, level unlocks, stars/ratings, rewards and saved progress.
Game Modes	Separate rules/configuration for Zen, timed, endless, survival, boss and challenge modes.
UI Navigation	Screens, overlays, dialogs, navigation state and adaptive presentation.
Theme & Style Engine	Tokens, visual themes, component styles, compatibility and live application.
Gem & Board Appearance	Gem skins, shapes, materials, textures, board surfaces and backgrounds.
Typography Engine	Built-in and imported fonts, font roles, weights, sizing and text treatments.
Layout Engine	Visibility, position, size, order, docking/arrangement, responsive layouts and workspaces.
Audio Engine	Music, sound buses, event mapping, playback, mixing, crossfades and user audio assets.
Customization/Design Lab	Editors, live preview, preset management, reset, undo/redo and apply scopes.
Content Pack Manager	Import/export, manifests, validation, dependencies, compatibility and safe storage.
Persistence	Local settings, profiles, saves, migration, backup and recovery.
Online Services	Optional accounts, cloud sync, leaderboards, social, events and community content.
Accessibility & Localization	Motion, contrast, typography, input, language and locale-aware presentation.
Diagnostics & QA	Logging, performance metrics, automated tests, compatibility and crash reporting.


Architecture rule: rendering and gameplay rules must not be inseparably coupled. A theme change must not change match logic; replacing a sound must not require changing the board engine; a new game mode should configure or extend rules through explicit mode logic rather than fork the whole application.
4. Release roadmap
IMMEDIATE PATCH RELEASE — v0.02.3 — Background Music & Silence Removal
Release type: Patch, not a feature milestone.
Purpose: Prism Pop currently has no background music, leaving the menus and gameplay completely silent. This patch adds a proper musical bed without pulling the full Audio Studio or the wider v0.18.0 audio-customization scope forward.

Scope:
- Bundle at least one original or appropriately licensed background-music track in the APK. Record its source and usage rights in the project.
- Play background music in the main menu and during gameplay so the game is no longer silent. The initial patch may reuse one track across both contexts; separate playlists and per-screen music arrive with the later audio system.
- Loop the track cleanly and avoid audible gaps, abrupt restarts or overlapping players.
- Keep playback managed by one lifecycle-aware audio component; Compose recomposition, board cascades, level changes and navigation must not create duplicate players or restart the track unexpectedly.
- Add a basic Music On/Off control and music-volume control in Settings. Persist both preferences locally.
- Start at a sensible moderate volume; respect mute and the saved user preference on every subsequent launch.
- Handle Android app lifecycle and audio-focus interruptions: pause or appropriately duck when interrupted, stop safely when the app is backgrounded, and resume only when appropriate and not muted.
- Keep music fully offline and included in the application package.
Explicitly excluded from this patch:
- Custom music importing or assigning tracks to individual events.
- Sound-effect libraries, custom SFX, audio profiles, random sound variation or advanced mixing.
- The full Audio Studio, which remains scheduled for v0.18.0.
Exit criteria:
- Music is audible in the main menu and gameplay on a real device; the app is no longer silent.
- Music loops without obvious gaps and does not restart during ordinary recomposition, swaps, cascades or level transitions.
- No duplicate playback, leaked player or stuck playback remains after pause/resume or app background/foreground transitions.
- Music mute and volume preferences persist across app restarts.
- Music remains available offline and its licensing/source is documented.
- Gameplay input, animation timing and board resolution remain responsive while music is playing.
PHASE I — Make the game genuinely good
The first priority is making the core game feel polished and making the rules robust. Customization breadth comes later; the foundations for it should be designed now.
v0.03.0 — Core Feel & Board Polish
Purpose: Make every normal interaction responsive, readable and satisfying.

Scope:
- Refine tap selection, tap-to-swap and swipe-to-swap behavior.
- Define clear valid-swap and invalid-swap feedback.
- Establish a reliable board state machine: idle, selected, swapping, resolving, refilling, cascading, won/lost and paused.
- Ensure input is accepted only in valid states and never becomes permanently locked.
- Improve jewel selection, swap, match, disappearance, falling and spawn timing.
- Add squash/stretch, anticipation, impact, bounce and stagger where they improve readability.
- Refine board spacing, jewel sizing, highlights, shadows and selection treatment.
- Make score and move changes legible and responsive.
- Add basic combo feedback and a properly timed status-message lifecycle.
- Add performance-safe animation cancellation and cleanup when leaving a level.
Exit criteria:
- No empty cells after a completed resolution.
- No invisible jewels participating in matches.
- No stale effects/messages carried between levels.
- No input deadlock after valid, invalid or interrupted actions.
- A complete play session can be finished repeatedly without board corruption.
- Animations remain smooth on supported low- and mid-range devices.
v0.04.0 — Special Gems & Power-Ups
Purpose: Add strategic rewards for larger or more deliberate matches.

Scope:
- Four-match special gem (row/column clear behavior, selected by explicit design rules).
- Five-match special gem (colour-selection or equivalent signature power).
- T/L-shaped match special.
- Special-gem activation and combination rules.
- Distinct visual identity, activation animation and audio event for each special.
- Preview/tutorial cues so players understand each power.
- Clear rules for overlapping matches and simultaneous special creation.
- Tests for special creation, activation, combinations and chain reactions.
Exit criteria:
- Special creation is deterministic and follows documented match-priority rules.
- Every special combination has a defined result.
- No duplicate activations, double scoring or stuck board states.
v0.05.0 — Objectives, Obstacles & Board Mechanics
Purpose: Give levels interesting goals beyond reaching a score.

Scope:
- Collect specified jewel colours.
- Clear tiles or layers.
- Breakable blockers and multi-hit obstacles.
- Locked, frozen, chained or covered jewels as distinct mechanics.
- Spread/spawn/route-style objectives where suitable to the board model.
- Objective progress UI and clear completion feedback.
- Level-specific move limits and optional timers.
- Rule interactions documented for obstacles, special gems and cascades.
- Level validation to detect impossible or contradictory configurations.
Exit criteria:
- Each objective type has automated rule tests and a clear player-facing explanation.
- Level goals cannot silently become impossible through an unsupported interaction.
v0.06.0 — Level Framework & Progression Foundation
Purpose: Replace hard-coded level behavior with data-driven levels and dependable progression.

Scope:
- Versioned level-definition schema.
- Level ID, board dimensions, starting layout, available pieces, move/time limits, goals, blockers and rewards.
- Level start, pause, resume, win, fail, retry and next-level lifecycle.
- Stars/medals or another clearly defined performance rating.
- Local save for unlocked levels and best results.
- Level preview / pre-level briefing.
- Data migration strategy for saved progression.
- Level schema validation and test fixtures.
Exit criteria:
- Levels can be added without rewriting screen code.
- Restart and next-level actions always create a clean session.
- Saved progress survives app restarts and updates safely.
v0.07.0 — Campaign Map & First Handcrafted Chapters
Purpose: Make the campaign feel like a real journey rather than a sequence of debug levels.

Scope:
- Branded world/region map.
- Chapter structure, level nodes and unlock paths.
- Distinct chapter visual identity and progression beats.
- A first curated set of handcrafted levels (quantity chosen after playtesting, not padded to hit a number).
- Level difficulty curve and tutorial introduction.
- Star/reward presentation and map animations.
- Replay of completed levels.
Exit criteria:
- Players can understand where they are, what is unlocked and what comes next.
- Chapter progression is persistent and recoverable.
v0.08.0 — Procedural Level Generation
Purpose: Build a controlled level-generation system to help expand content without producing random, unplayable boards.

Scope:
- Seeded procedural generation.
- Difficulty profiles and constraints.
- In-app level editor foundation: place/configure supported board pieces, set objectives and limits, preview, test/play, validate and save custom levels.
- Level-editor undo/redo, duplicate and reset; level JSON import/export uses the same validated schema as campaign content.
- Board solvability and objective reachability checks.
- Automated play/simulation for candidate validation.
- Generation metadata and reproducibility.
- Hand-authored exceptions and tuning overrides.
- Duplicate/near-duplicate detection for generated layouts where practical.
Exit criteria:
- The same seed and generator version reproduce the same level.
- Generated levels pass solvability and objective checks before being offered to players.
- Procedural content supplements quality-controlled design; it does not replace it blindly.
v0.09.0 — Boss Levels & Set-Piece Challenges
Purpose: Introduce memorable campaign encounters and mechanics that change the rhythm of play.

Scope:
- Boss encounter framework.
- Boss health/phase/objective rules.
- Multi-stage boss behaviors tied to board events.
- Boss telegraphs and fair warning for threats.
- Dedicated boss UI, transitions, audio and reward presentation.
- Challenge-room and special-rule level templates.
Exit criteria:
- Boss rules are readable, fair and testable.
- Every boss can be completed through intended gameplay and has a clear fail/retry path.
v0.10.0 — Alternate Core Game Modes
Purpose: Make Prism Pop replayable beyond the campaign.

Scope:
- Zen mode (relaxed play, no conventional fail pressure).
- Time Attack.
- Endless mode.
- Survival mode with escalating pressure/difficulty.
- Mode-specific scoring and session summaries.
- Mode-specific settings and control rules.
- Mode selection UI.
Exit criteria:
- Each mode has a defined ruleset, session lifecycle and scoring model.
- One mode's state cannot leak into another mode or the campaign.
v0.11.0 — Daily, Weekly & Rotating Challenges
Purpose: Create reasons to return without making the offline game dependent on a server.

Scope:
- Daily challenge using a date-based or seeded local schedule.
- Weekly challenge and longer-form challenge sets.
- Rotating modifiers and constrained objectives.
- Local completion records and streak presentation (without punitive mechanics).
- Offline challenge availability with clearly defined refresh behavior.
- Optional online verification hooks reserved for later.
Exit criteria:
- Challenge generation is deterministic for its defined period.
- Device clock changes and offline use do not corrupt local records.
v0.12.0 — Rewards, Achievements & Player Progression
Purpose: Give campaign and modes meaningful long-term progression.

Scope:
- Achievement system with clear unlock conditions.
- Collectible rewards and cosmetic unlocks.
- Player profile and statistics stored locally.
- Session history / personal bests.
- Reward inventory with ownership and duplicate handling.
- Optional progression goals that do not block core gameplay.
- Reward presentation and claim flows.
Exit criteria:
- Rewards cannot be duplicated by repeated taps or app interruption.
- Achievements trigger consistently and are locally persisted.
v0.13.0 — Offline Save, Recovery & Content Scale
Purpose: Make the single-player game dependable as content grows.

Scope:
- Robust local save format and schema migration.
- Crash/interruption recovery for safe points in gameplay.
- Backup/export of local progression.
- Corruption detection and recovery path.
- Campaign content pipeline suitable for thousands of levels.
- Batch validation for large level sets.
- Performance and memory profiling for long sessions.
- Foundation for a 10,000+ level campaign, delivered in quality-controlled chapters/packs.
Exit criteria:
- Core gameplay and previously unlocked content work completely offline.
- Save migrations are tested from earlier supported versions.
- Large level collections can be indexed and loaded without UI stalls.
PHASE II — Build the customization platform
Customization should not be bolted on as hundreds of disconnected settings. This phase creates the engine and then exposes it through the Design Lab.
v0.14.0 — Rendering, Theme Tokens & Style Architecture
Purpose: Create the visual foundation that all future customization depends on.

Scope:
- Centralized design tokens: colour, surface, typography, shape, elevation, spacing and motion.
- Separate complete themes from component styles and presets.
- Theme compatibility declarations and fallback behavior.
- Launcher/app icon appearance variants with actual Android launcher-icon switching where supported (not just a preview image).
- Theme preview and apply without restarting the game where safe.
- Light/dark/contrast variants where appropriate.
- Baseline theme pack and visual regression snapshots.
- Theme versioning and stable IDs.
Exit criteria:
- Changing a theme updates every declared supported component consistently.
- Unsupported theme properties fall back safely rather than breaking the UI.
- Gameplay rules are not changed by a visual theme.
v0.15.0 — Gem, Tile & Board Designer
Purpose: Give players deep control over the central visual object of the game.

Scope:
- Gem appearance packs and independent gem skins.
- Gem shape, silhouette, outline, texture, material and colour variants.
- Glass, crystal, jelly, liquid, metallic, gemstone, fantasy, retro/pixel, holographic and flat styles.
- Reflection, transparency, glow, shadow and highlight controls where supported.
- Tile/cell appearance and board frame/surface styles.
- Match, selection, swap and destruction appearance profiles.
- Asset-pack support for custom gem artwork with validation.
Exit criteria:
- Every gem type remains visually distinguishable, including under accessibility settings.
- Custom assets cannot break board geometry or cause unbounded memory use.
v0.16.0 — Background, Colour & Visual Effects Designer
Purpose: Make the play space and ambient presentation customizable.

Scope:
- Background gallery and custom background packs.
- Colour laboratory with palettes, gradients and per-component overrides.
- Particle presets, trails, match bursts, ambient particles and screen effects.
- Glow, blur, shadows and intensity controls where hardware permits.
- Background motion and parallax settings.
- Effect quality/performance presets.
- Preview and reset per category.
Exit criteria:
- Visual effects respect performance quality and reduced-motion settings.
- Colour choices remain readable and do not hide gameplay state.
v0.17.0 — Typography Studio & Font Import
Purpose: Make typography independently customizable across the product.

Scope:
- Built-in font library: sans-serif, serif, monospace, rounded, geometric, display, handwritten, decorative, retro, futuristic, condensed and experimental.
- Import .ttf and .otf; investigate variable-font support and implement only when reliable.
- Font family, weight, size, letter spacing, line height, colour, gradient, shadow, outline, alignment and casing controls as supported by each font/render path.
- Independent roles for menus, level numbers, score counters, buttons, dialogs, settings, notifications, HUD and leaderboards.
- Number styling independent from general body text.
- Font preview, fallback and malformed-font rejection.
Exit criteria:
- Missing or invalid imported fonts fall back safely.
- Text remains legible at supported sizes and screen densities.
- Font import cannot load executable content or access arbitrary files beyond user selection.
v0.18.0 — Audio Engine & Audio Studio
Purpose: Make audio an editable system rather than a few fixed sound files.

Scope:
- Separate audio buses for master, music, UI, gameplay, ambient and effects.
- Event mapping for swap, match, combo, special gem, reward, level start, victory, failure and notifications.
- Independent volume controls and mute options.
- Import MP3, WAV, OGG and FLAC where supported by the chosen playback stack/device.
- Assign custom sounds to supported events.
- Sound variation, randomized selection, looping, crossfading, balance and audio ducking where meaningful.
- Separate menu, gameplay, ambient and boss music profiles.
- Preview, reset and remove imported audio.
Exit criteria:
- Audio settings apply predictably and persist.
- Audio playback does not block board resolution or cause frame drops.
- Unsupported formats are rejected with useful feedback.
v0.19.0 — Animation Studio & Transition Designer
Purpose: Expose the animation engine through meaningful, safe customization controls.

Scope:
- UI animation categories: button press, navigation, menu opening/closing, tab switch, dialog, notification and loading.
- Gameplay animation categories: selection, swapping, invalid return, matching, destruction, gravity, refill, special activation, combos, victory and failure.
- Screen transitions: fade, slide, zoom, blur, flip, morph, dissolve, particle, liquid, glitch, circular reveal and 3D rotation where technically supported.
- Per-animation duration, speed, direction, easing, delay, intensity, particle count, blur, motion and sound synchronization when relevant.
- Global animation intensity and reduced-motion mode.
- Preview and restore defaults.
Exit criteria:
- Custom timings cannot break the game state machine or leave actions unresolved.
- Reduced-motion mode has meaningful coverage, not just one global toggle.
- Unsupported parameters are hidden rather than presented as nonfunctional controls.
v0.20.0 — Layout Engine & Visual Layout Editor
Purpose: Allow the player to arrange the interface, not merely recolour it.

Scope:
- Visibility/hide controls for supported interface components.
- Position, size, ordering, alignment and arrangement controls.
- Main menu, navigation, buttons, panels, HUD, score, level information, settings and game-area layouts.
- Portrait and landscape layouts with independent configurations.
- Layout presets: classic mobile, compact, spacious, minimalist, dashboard, arcade, tablet, landscape and experimental.
- Drag/reposition editor with snapping, safe areas and reset-to-default.
- Undo/redo and preview.
- Constraints that prevent essential game controls from being permanently inaccessible.
Exit criteria:
- Layout changes survive restart and adapt to supported screen sizes.
- A safe default layout is always recoverable.
- Active gameplay remains usable even when optional panels are hidden.
v0.21.0 — JSON Import/Export & Content Pack Format
Purpose: Make customizations portable and shareable.

Scope:
- Defined schemas for Theme JSON, Typography JSON, Animation JSON, Sound JSON, Layout JSON, Preset JSON, Level JSON and Effects JSON.
- Versioned pack manifest with IDs, names, author metadata, compatibility declarations, dependencies and asset references.
- Export/import of individual configurations and bundled packs containing JSON plus fonts, images and audio.
- A native Prism Pop pack extension/container format (final extension chosen during implementation).
- Preview before apply and clear conflict handling.
- Validation, size limits, path sanitization, safe decoders, dependency checks and rollback on failed import.
- Never execute scripts or arbitrary code from imported content.
Exit criteria:
- Invalid, malformed, incompatible or oversized packs are rejected safely.
- Failed imports leave the existing game configuration untouched.
- Exported packs can be re-imported on a clean installation within the declared compatibility range.
v0.22.0 — Presets, Profiles & Workspace Management
Purpose: Let users maintain and switch between multiple complete identities.

Scope:
- Complete customization profiles combining theme, style, typography, layout, animation, audio, gems and effects.
- Examples such as Windows Aero-inspired, Cyberpunk, Minimalist Zen, Retro Arcade and Liquid Glass profiles.
- Unlimited local profiles subject to practical storage limits.
- Duplicate, rename, export, import, favourite, preview and delete.
- Apply globally or selectively by category.
- Undo/redo, reset individual category and reset profile.
- Backup and restore profiles.
Exit criteria:
- Switching profiles applies all declared settings consistently.
- Missing dependencies are reported and handled with compatible fallbacks.
- Profiles cannot overwrite one another without explicit user action.
v0.23.0 — Design Lab Experience
Purpose: Bring the customization tools together in one coherent workspace.

Design Lab sections:
1. Theme Gallery
2. Style Explorer
3. Typography Studio
4. Layout Designer
5. Animation Studio
6. Audio Studio
7. Gem Designer
8. Background Designer
9. Particle Designer
10. Colour Laboratory
11. Import & Export
12. Custom Presets
13. Accessibility Studio
14. Community Gallery entry point (community service arrives later)
Shared editor capabilities:
- Live preview.
- Save, duplicate and rename.
- Undo/redo.
- Reset and restore defaults.
- Import/export.
- Apply globally or selectively.
- Preview without disrupting an active game.
- Basic, Advanced and Expert modes to avoid overwhelming new players.
Exit criteria:
- No editor is merely a mockup: controls must connect to real settings.
- Basic users can apply a preset without understanding advanced properties.
- Advanced users can edit individual components; Expert users can work with supported imports and detailed parameters.
v0.24.0 — Theme & Customization Content Library
Purpose: Establish a substantial, quality-controlled built-in library.

Target families:
- Operating systems: Windows XP/7/Vista Aero/11-inspired, macOS-inspired.
- Linux desktop: KDE Plasma, GNOME, Ubuntu and Fedora-inspired.
- Mobile UI: iOS, One UI, Pixel UI and Nothing OS-inspired.
- Material: Material You and Material 3 Expressive-inspired.
- Glass: glassmorphism, frosted glass and liquid-glass-inspired.
- Minimal: Swiss, Scandinavian and minimalist.
- Brutalist: neo-brutalism and industrial.
- Retro: Y2K, vaporwave, CRT and arcade.
- Futuristic: cyberpunk, synthwave and holographic.
- Natural: botanical, ocean, forest and desert.
- Luxury: gold, platinum, marble and obsidian.
- Fantasy: medieval, magical and enchanted.
- Seasonal: Halloween, Christmas, winter and summer.
- Artistic: watercolor, oil-painting, sketch and pixel art.
- Playful: pastel, bubblegum, candyland and cartoon.
Aspirational library targets (not a requirement to fabricate repetitive content):
Content category	Long-term target
Complete themes	200+
Interface/component styles	100+
Typography configurations	50+
Animation presets	100+
Transition effects	30+
Sound profiles	50+
Gem appearances	100+
Backgrounds	100+
Layout presets	30+
Particle presets	50+


Exit criteria:
- Content is genuinely distinct, documented and visually reviewed.
- Theme, style and preset remain separate concepts.
- Content targets are met through useful variety, not superficial colour swaps.
PHASE III — Make Prism Pop a complete platform
v0.25.0 — Accessibility, Localization & Device Adaptation
Purpose: Make the expanding game usable by more people and on more Android devices.

Scope:
- Reduced motion and effect intensity profiles.
- Text scaling and robust layout at larger font sizes.
- High-contrast options and colour-independent gem recognition.
- Haptics toggle and intensity where supported.
- Touch target sizing and optional control alternatives.
- Screen-reader descriptions for menus, settings and key gameplay status.
- Localization framework and externalized strings.
- Locale-aware numbers, pluralization and date presentation.
- Portrait/landscape and tablet/foldable responsive behavior.
Exit criteria:
- Accessibility settings affect actual game behavior and presentation.
- No major screen becomes unusable at supported text scaling or orientation changes.
- String resources are ready for translation without hard-coded UI copy.
v0.26.0 — Performance, Stability & Security Hardening
Purpose: Prepare the local game and customization engine for larger content and broader testing.

Scope:
- Profiling on low-, mid- and high-tier devices.
- Memory, battery, startup and frame-time optimization.
- Asset caching and safe eviction.
- Large campaign/content library performance.
- Import security audit and malformed-asset tests.
- Save corruption and migration testing.
- Automated game-engine regression suite.
- UI/navigation and device-compatibility test matrix.
- Crash/error diagnostics with privacy-conscious local logging.
Exit criteria:
- No known critical gameplay, save, import or progression blockers.
- Performance budgets defined and met on the agreed supported-device baseline.
- Regression tests run on every build.
v0.27.0 — Accounts, Optional Cloud Backup & Sync
Purpose: Add online convenience without making the offline game dependent on a network.

Scope:
- Optional account/guest identity model.
- Cloud backup and synchronization for progression and supported customization profiles.
- Conflict resolution when the same profile changes on multiple devices.
- Explicit sync status and manual retry.
- Offline queue and reconnect handling.
- Account data export and deletion path.
- Secure authentication/session storage.
Exit criteria:
- Guest/offline play remains fully functional.
- Sync conflicts never silently erase newer local progress.
- Network failure cannot block launching or playing the core game.
v0.28.0 — Leaderboards, Friends & Events
Purpose: Add optional social competition and scheduled content.

Scope:
- Online leaderboards for eligible modes/challenges.
- Friend connections or invitation mechanism.
- Friend scores and comparison views.
- Time-limited events and event-specific levels.
- Server-side validation for competitive submissions where needed.
- Privacy controls, reporting/blocking and anti-cheat considerations.
- Clear separation between verified online results and local offline records.
Exit criteria:
- Online status and ranking provenance are clear.
- Network loss does not damage local play.
- Social features include privacy and abuse-control basics before public release.
v0.29.0 — Community Content Gallery & Marketplace Foundation
Purpose: Let players share and discover customization and level content.

Scope:
- Community theme/preset/content gallery.
- Upload and download of validated content packs.
- Creator profile and attribution metadata.
- Ratings, favourites, collections and preview.
- Search, category, tag and compatibility filters.
- Reporting and moderation workflow.
- Free community sharing as the initial model; commercial features are a separate future decision.
- Download/update/version handling and dependency management.
Exit criteria:
- Community content is validated before installation and can be removed cleanly.
- Reporting, attribution, takedown and moderation procedures exist before wide public access.
- Users can use local content without joining the community service.
v0.30.0 — Content Scale, Beta & Release Candidate
Purpose: Freeze the feature set and validate the whole product as an integrated game.

Scope:
- Expand the handcrafted campaign and validated procedural content pipeline toward the 10,000+ level ambition.
- Complete launch-quality content for every promised core game mode.
- Fill major theme/style/asset library gaps based on the published content targets.
- Finalize Design Lab onboarding and default presets.
- End-to-end testing: new install, upgrade, offline play, save migration, import/export, profile switching, cloud sync and community flows.
- Closed/open beta feedback and issue triage.
- Performance, compatibility, accessibility and security audits.
- Localization review for shipped languages.
- Store listing assets, screenshots, privacy disclosures and support documentation.
- Feature freeze; only fixes and release-critical changes accepted.
Exit criteria:
- No unresolved release-blocking defects.
- Full release checklist passes.
- All advertised launch features are implemented, tested and documented.
v1.0.0 — Prism Pop: First Full Release
Purpose: Ship the first stable, complete Prism Pop experience.

Release requirements:
- Polished match-3 gameplay with stable board resolution and special mechanics.
- Campaign, progression and the game modes explicitly designated for 1.0.
- Offline-first play and reliable local saves.
- Production-quality menus, board presentation, animations, effects and audio.
- Working Design Lab with real customization controls.
- Built-in themes/styles and supported custom imports.
- Typography, layout, gem, animation and audio customization at the implemented scope.
- Safe JSON/content-pack import/export.
- Accessibility and supported localization coverage.
- Optional online functionality that does not compromise offline play.
- Crash, performance, compatibility and regression test sign-off.
- User-facing help, privacy information, version history and support path.
1.0 means the advertised feature set is stable and trustworthy. It does not mean every long-term library target or every future community idea has to be complete. More themes, assets, levels and platform services can continue to arrive after 1.0.
5. Cross-version feature inventory — nothing gets forgotten
This is the master scope checklist. A feature may appear in more than one release because its foundation, editor and content library arrive at different stages.
A. Core match-3 gameplay
- [ ] Reliable selection and tap/swipe swapping.
- [ ] Valid/invalid swap handling.
- [ ] Match detection for horizontal, vertical and supported compound shapes.
- [ ] Gravity, refill and controlled cascades.
- [ ] No empty cells, duplicate resolution or stuck state.
- [ ] Scoring, move limits and optional timers.
- [ ] Combo and chain-reaction feedback.
- [ ] Special gems and combinations.
- [ ] Obstacles, blockers and layered mechanics.
- [ ] Multiple objectives and objective UI.
- [ ] Win, fail, retry, pause and resume flows.
- [ ] Tutorials and contextual explanations.
- [ ] Seeded simulation and automated gameplay tests.
B. Campaign, content and progression
- [ ] Data-driven level format.
- [ ] Handcrafted levels and chapters.
- [ ] Procedural generation and solvability validation.
- [ ] Long-term 10,000+ campaign target.
- [ ] World/region map and unlock path.
- [ ] Bosses and special encounters.
- [ ] Level editor and test/play mode.
- [ ] Import/export of level definitions.
- [ ] Endless, Zen, Time Attack and Survival.
- [ ] Daily/weekly and rotating challenges.
- [ ] Event levels and challenge sets.
- [ ] Stars/ratings, achievements, rewards and stats.
- [ ] Save, backup, migration and recovery.
C. Visual identity and themes
- [ ] Complete themes.
- [ ] Component-level styles.
- [ ] Presets distinct from themes and styles.
- [ ] Operating-system-inspired theme families.
- [ ] Linux desktop-inspired theme families.
- [ ] Mobile UI-inspired theme families.
- [ ] Material, glass, minimal and brutalist families.
- [ ] Retro, futuristic, natural, luxury and fantasy families.
- [ ] Seasonal, artistic and playful families.
- [ ] Live preview, fallback, compatibility and reset.
D. Typography
- [ ] Built-in font library and font categories.
- [ ] TTF and OTF import.
- [ ] Variable font support if technically reliable.
- [ ] Weight, size, spacing and line-height controls.
- [ ] Colour, gradient, shadow and outline controls.
- [ ] Alignment and casing controls.
- [ ] Independent font roles for each major UI area.
- [ ] Number-specific typography.
- [ ] Font configuration import/export.
E. Gem, board and background customization
- [ ] Gem shape, colour, texture and material.
- [ ] Glass, crystal, jelly, liquid, metallic and gemstone looks.
- [ ] Fantasy, retro, futuristic and minimal looks.
- [ ] Reflection, transparency, glow, outline and shadow.
- [ ] Selection, match and destruction appearance.
- [ ] Board surface, cell, frame and background styles.
- [ ] Custom artwork/asset packs.
- [ ] Background gallery, palettes and gradients.
F. Animation and effects
- [ ] UI interaction and navigation animations.
- [ ] Gameplay swap, match, clear, fall and refill animations.
- [ ] Special gem and combo sequences.
- [ ] Victory, failure, reward and level transition effects.
- [ ] Fade, slide, zoom, blur, flip, morph and dissolve transitions.
- [ ] Particle, liquid, glitch, circular reveal and 3D transitions where supported.
- [ ] Easing, duration, speed, direction and delay.
- [ ] Intensity, blur, movement and particle controls where relevant.
- [ ] Sound synchronization.
- [ ] Global animation intensity and reduced motion.
- [ ] Effects quality/performance controls.
G. Audio
- [ ] v0.02.3 patch: bundled offline background music in menu and gameplay, clean looping, basic mute/volume controls and lifecycle/audio-focus handling.
- [ ] Music, UI, gameplay, ambient and effects buses.
- [ ] Individual event-to-sound mapping.
- [ ] MP3, WAV, OGG and FLAC support subject to platform decoder capability.
- [ ] Custom sound import and assignment.
- [ ] Sound variation and randomized alternatives.
- [ ] Looping, crossfading, balance and ducking.
- [ ] Separate music profiles for menu, gameplay and boss encounters.
- [ ] Audio profiles and import/export.
H. Layout and interface
- [ ] Main menu arrangement.
- [ ] Navigation and button placement.
- [ ] HUD, score and level information layout.
- [ ] Panel visibility, size, position and ordering.
- [ ] Board position and responsive sizing.
- [ ] Portrait and landscape layouts.
- [ ] Tablet/foldable layouts.
- [ ] Layout presets and visual editor.
- [ ] Drag/reposition, snapping and safe areas.
- [ ] Undo/redo, reset and workspace recovery.
- [ ] User-defined saved workspaces.
I. Design Lab and customization data
- [ ] Theme Gallery and Style Explorer.
- [ ] Typography Studio.
- [ ] Layout Designer.
- [ ] Animation Studio.
- [ ] Audio Studio.
- [ ] Gem, background, particle and colour designers.
- [ ] Import/export center.
- [ ] Presets and profiles.
- [ ] Live preview, undo/redo, duplicate and reset.
- [ ] Basic, Advanced and Expert experiences.
- [ ] Compatibility declarations and migration.
- [ ] Secure JSON and asset-pack validation.
J. Online and community
- [ ] Optional accounts/guest identity.
- [ ] Optional cloud backup and sync.
- [ ] Friends and leaderboards.
- [ ] Online events and verified challenges.
- [ ] Community content gallery.
- [ ] Upload/download and creator attribution.
- [ ] Ratings, favourites, collections and search.
- [ ] Reporting, moderation and content removal.
- [ ] Offline fallback for every core gameplay function.
K. Accessibility, localization, performance and security
- [ ] Reduced motion and contrast options.
- [ ] Scalable text and readable UI.
- [ ] Colour-independent gem recognition.
- [ ] Haptics and touch target controls.
- [ ] Screen-reader labels and meaningful state descriptions.
- [ ] Localization-ready strings, plurals and number formatting.
- [ ] Responsive device/orientation support.
- [ ] Performance budgets and profiling.
- [ ] Save migration and corruption recovery.
- [ ] Safe import validation, path sanitization and asset limits.
- [ ] Privacy-conscious diagnostics and data controls.
6. Aspirational content targets
These are long-term library targets, not a demand to manufacture hundreds of repetitive options before the game is good.
Library	Long-term target	Quality rule
Complete themes	200+	Each must have a coherent and recognizable identity.
Component styles	100+	Each changes a real supported component property.
Typography configurations	50+	Must remain legible and correctly rendered.
Animation presets	100+	Must be stable, tunable and state-safe.
Transition effects	30+	Must degrade gracefully on unsupported devices.
Sound profiles	50+	Must be balanced and genuinely distinguishable.
Gem appearances	100+	Must preserve readability and gem identity.
Backgrounds	100+	Must not reduce board contrast or performance.
Layout presets	30+	Must be usable on their target form factors.
Particle presets	50+	Must respect quality and reduced-motion settings.


A category does not need twelve meaningless knobs. It should have at least a dozen meaningful choices where the category naturally supports them. Every option must have a real effect, a defined scope and a reset path.
7. Quality gates for every milestone
Every milestone release should pass the relevant gates below before it is considered complete.
Gameplay gate
- Board state remains valid through swaps, matches, cascades, pause/resume and level transitions.
- No permanent holes, ghost pieces, duplicate scoring or stuck input.
- Win/loss rules are deterministic and tested.
- Every new mechanic has positive and negative test cases.
UX and presentation gate
- The feature is understandable without developer knowledge.
- Loading, empty, success, failure and error states are designed.
- Motion is purposeful, interruptible and compatible with reduced-motion settings.
- Screens work on supported screen sizes and orientations.
Customization gate
- Every control affects a real property.
- Preview and reset work.
- Values persist correctly.
- Unsupported combinations fail safely.
- Changing appearance cannot change gameplay rules.
Import/content gate
- Schema and compatibility checks pass.
- Assets are size-limited and decoded safely.
- No imported code is executed.
- Import is atomic: a failed import does not partially corrupt existing settings.
Engineering gate
- Unit tests for core rules and data models.
- Integration tests for major flows.
- Resource and save migration tests where relevant.
- Build and APK artifact verification through GitHub Actions.
- Regression test against issues found in earlier releases.
Release gate
- Known critical/high-severity issues are resolved or explicitly blocked from release.
- Changelog and user-facing notes are written.
- Version numbers and migration behavior are correct.
- A real-device test pass is completed before declaring the feature stable.
8. Explicitly deferred / not promised for 1.0
The following are valid long-term ideas but should not be allowed to destabilize the first full release:
- A paid marketplace or creator monetization system.
- User scripting or executable plugins.
- Cross-platform desktop/iOS ports.
- Real-time multiplayer, unless separately researched and scoped.
- Unlimited user-generated online content without moderation.
- Every aspirational library target being complete at launch.
- Fully arbitrary UI rearrangement that can make the game unusable.
- Any import format that executes scripts or unrestricted external resources.
These may be reconsidered after the core game and 1.0 platform are stable.
9. How roadmap changes are governed
To prevent scope drift:
1. New ideas go into a Backlog / Future Ideas section first.
2. A feature is assigned to a release only after its dependencies and acceptance criteria are understood.
3. Moving a feature between releases is allowed, but the change must be recorded here.
4. Removing or reducing a feature requires an explicit scope decision; it should not disappear silently.
5. Each release gets a short implementation specification before coding begins.
6. A release is not marked complete based only on a successful compile. The user-facing behavior must be tested.
7. Bugs discovered during device testing may create patch releases without forcing a roadmap renumbering.
Suggested per-release specification template
- Release number and name
- Goal / player benefit
- Included features
- Explicit exclusions
- Architecture/modules affected
- Dependencies
- UI/UX behavior
- Data schema and migration impact
- Accessibility and performance considerations
- Automated test plan
- Device test checklist
- Acceptance criteria
- Changelog
10. Immediate next steps
1. Save this document in the GitHub repository as ROADMAP.md.
2. Treat v0.02.2 as the current working baseline.
3. Implement and real-device-test the v0.02.3 background-music patch before starting the next feature milestone.
4. After v0.02.3 is verified, write the v0.03.0 implementation specification and audit the existing source against the architecture in this roadmap.
5. Build v0.03.0 around core gameplay feel, interaction reliability and animation state correctness.
6. Keep the level editor on the roadmap as a real authoring tool, not merely a JSON text editor.
7. Do not begin the large customization UI until the rendering, theme-token and layout foundations are ready.
The roadmap is the product contract. The individual release specifications are the engineering contracts.
End of master roadmap.
