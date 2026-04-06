# SuperRunner LibGDX Migration

This folder contains the new LibGDX version of SuperRunner.

## Step 1 Status

Step 1 scaffolds a runnable LibGDX multi-module project with:
- `core` shared game code
- `lwjgl3` desktop launcher
- `html` web launcher

At this stage, the app shows a simple "Step 1" screen to verify the build and launch pipeline.

## Step 2 Status

Step 2 establishes viewport and coordinate-system parity for the migration:
- Fixed virtual UI size of `480x320` (landscape), matching the current Android UI baseline
- Resize-safe rendering via `FitViewport`
- Y-up world/UI coordinates for easier parity with existing gameplay rendering

At this stage, the app shows a "Step 2" status screen including current window size and virtual UI size to verify scaling behavior on desktop and browser.

## Step 3 Status

Step 3 ports the initial visual asset baseline from the Android version:
- Copied existing game assets from `android/app/src/main/assets` into `libgdx/assets`
- Added a core asset loader in `GameAssets`
- Replaced text-only placeholder rendering with a menu-like screen using original `background.png` and `items.png` regions
- Added basic click/touch handling for the sound icon area to validate input mapping in virtual coordinates

At this stage, the app should visually resemble the original main menu branding baseline.

## Step 4 Status

Step 4 ports screen-flow scaffolding from the Android version into LibGDX screens:
- Refactored core app host to a LibGDX `Game` with dedicated screens
- Added `MainMenuScreen`, `HighscoresScreen`, and `GameScreen`
- Wired menu input so `PLAY`, `HIGHSCORES`, and sound toggle are interactive
- Added persistent settings/highscores storage via `Preferences`
- Added a runnable gameplay scaffold state machine (`READY`, `RUNNING`, `PAUSED`, `GAME_OVER`) as a migration-safe bridge

At this stage, navigation now works end-to-end and highscores are populated from scaffolded runs, while full world/entity gameplay is still pending port from the Android classes.

## Step 5 Status

Step 5 ports the first real gameplay systems from the Android implementation:
- Added a new `world` model package in core with gameplay entities (`Rabbit`, `Dog`, `Hole`, `Carrot`, `Sausage`, etc.)
- Ported `World` update/collision/state logic (`RUNNING`, `NEXT_LEVEL`, `GAME_OVER`) with track trails and tunnel/hole transitions
- Ported world rendering flow via `WorldRenderer` using world-space camera framing (`15x10` frustum)
- Extended `GameAssets` with `rabbititems2.png` regions and character animations required by world rendering
- Replaced scaffolded `GameScreen` loop with world-driven update/render and original-style pause/ready/game-over UI flow

At this stage, `PLAY` now runs a world-based gameplay loop instead of placeholder scaffolding.

## Step 6 Status

Step 6 restores part of the original audio behavior and tightens gameplay flow:
- Added looping background music using `shadows.wav`
- Added click, coin, and dog sound effects from the original asset set
- Wired menu toggle to actually pause/resume music at runtime
- Wired world callbacks and pause/menu transitions to sound effects
- Removed a duplicate/unused game-state constant in `GameScreen`
- **Audio Lock Fix**: Web browser audio context now defers playback until the first user gesture (tap/click) to comply with browser autoplay policies
- **Settings Migration**: Sound now defaults to on for new installs; existing saved preferences are migrated to re-enable sound after the fix

At this stage, sound on/off affects both menu music and gameplay effects again. Browser-based app respects audio context unlock requirements.

### Current Controls (Step 6)

- `Tap` on screen to start from READY state
- `Arrow keys` or `WASD` steer movement input
- The on-screen slider overlay hides after the first arrow-key input
- `Tap` pause icon (top-right) to pause
- In pause menu: tap top option area to resume, bottom option area to quit to main menu

### Temporary Debug UI

- The main menu currently shows outline rectangles for `PLAY` and `HIGHSCORES` hit zones to verify browser click mapping. These can be removed once interaction is fully signed off.

## Known Issues & Next Steps

- **GWT Compilation Time**: The first GWT compilation can take several minutes due to type erasure and JavaScript source generation. Subsequent compiles are faster. Use `:html:dist` for production builds and `:html:superDev` for rapid iteration during development.
- **Browser Audio Context**: Audio now correctly defers until the first user interaction. Verify sound works by tapping the menu after the page loads.
- **Gameplay Parity**: Movement feel, animations, and collision behavior may differ from the Android version. These tuning details are next candidates for polish.

## Next Recommended Tasks

1. **Remove Debug UI**: Delete the temporary game-hitzone outlines from `MainMenuScreen` once UI behavior is confirmed.
2. **Gameplay Polish**: Tune movement acceleration, spring physics, and animation timing to match Android feel.
3. **Performance Optimization**: Profile GWT web target to identify any bottlenecks in rendering or state updates.
4. **Browser Compatibility**: Test on Firefox, Safari, and mobile browsers to catch platform-specific rendering or input issues.

## Project Structure

- `core/src/main/java/se/gubboit/superrunner/SuperRunnerGame.java`
- `core/src/main/java/se/gubboit/superrunner/GameAssets.java`
- `core/src/main/java/se/gubboit/superrunner/GameSettings.java`
- `core/src/main/java/se/gubboit/superrunner/MainMenuScreen.java`
- `core/src/main/java/se/gubboit/superrunner/HighscoresScreen.java`
- `core/src/main/java/se/gubboit/superrunner/GameScreen.java`
- `core/src/main/java/se/gubboit/superrunner/world/`
- `lwjgl3/src/main/java/se/gubboit/superrunner/lwjgl3/Lwjgl3Launcher.java`
- `html/src/main/java/se/gubboit/superrunner/client/HtmlLauncher.java`

## Requirements

- JDK 11+
- `JAVA_HOME` must point to a valid JDK installation
- Gradle 8+ (recommended), or generate a local wrapper in this folder

## One-Time Setup (Recommended)

From this `libgdx` folder, generate a local Gradle wrapper:

```bash
gradle wrapper --gradle-version 8.10.2
```

After this, use `./gradlew` (or `gradlew.bat` on Windows) for all commands below.

If `gradle` is not recognized on Windows, use the portable binary directly:

```powershell
.\.tools\gradle-8.10.2\bin\gradle.bat :lwjgl3:run
.\.tools\gradle-8.10.2\bin\gradle.bat :html:superDev
.\.tools\gradle-8.10.2\bin\gradle.bat :html:dist
```

## Run Desktop

From this `libgdx` folder:

```bash
gradle :lwjgl3:run
```

With local wrapper (recommended):

```powershell
.\gradlew.bat :lwjgl3:run
```

## Run Web (Development Server)

From this `libgdx` folder:

```bash
gradle :html:superDev
```

With local wrapper (recommended):

```powershell
.\gradlew.bat :html:superDev
```

`superDev` starts a development web server and keeps running by design. Stop it with `Ctrl+C` when you are done.

Then open:

- <http://localhost:8080>

## Faster Web Dev Loop (Recommended)

For day-to-day iteration, avoid full `dist` builds and avoid `clean` unless needed.

Use two terminals:

1. Terminal A (web server):

```powershell
.\.tools\gradle-8.10.2\bin\gradle.bat -p . :html:appRunWar
```

2. Terminal B (GWT incremental compiler / code server):

```powershell
.\.tools\gradle-8.10.2\bin\gradle.bat -p . :html:gwtSuperDev
```

Open the app with code server enabled:

- <http://localhost:8080/index.html?gwt.codesvr=127.0.0.1:9876>

If `gwtSuperDev` is not running, use the plain URL instead:

- <http://localhost:8080/index.html>

If Chrome shows a message about a missing/unsupported plugin, it usually means the `gwt.codesvr` URL is open while the code server is not actually available on `127.0.0.1:9876`.

Why this is faster:

- `gwtSuperDev` recompiles only changed Java code and supports quick reload cycles.
- `appRunWar` ensures `html.nocache.js` and web assets are served correctly on `8080`.
- You avoid repeated full optimization/packaging done by `dist`.

Performance tips for fast iterations:

- Do not use `--no-daemon` for normal development.
- Do not run `:html:clean` unless output is clearly stale.
- Do most gameplay debugging on desktop first:

```powershell
.\.tools\gradle-8.10.2\bin\gradle.bat -p . :lwjgl3:run
```

Use web runs for browser-specific checks (input, audio unlock, loading, rendering differences).

### Pre-Web Check Checklist

Use this before switching from desktop to web validation:

1. Desktop launch succeeds (`:lwjgl3:run`) with no startup exceptions.
2. Main menu flow works end-to-end: `PLAY`, `HIGHSCORES`, sound toggle, pause/resume, quit to menu.
3. Core gameplay sanity passes: movement, collisions, score updates, game-over transition.
4. Asset sanity passes: no missing textures, audio files, or runtime file-not-found errors.
5. Build sanity passes:

```powershell
.\.tools\gradle-8.10.2\bin\gradle.bat -p . :core:build
```

6. Only then run web verification:

```powershell
.\.tools\gradle-8.10.2\bin\gradle.bat -p . :html:dist
```

If all six pass, the web check is a browser-compatibility pass, not a core gameplay debug pass.

## Build Web Distribution

```bash
gradle :html:dist
```

With local wrapper:

```powershell
.\gradlew.bat :html:dist
```

Generated output is under `html/build/dist`.

## Notes

- Android source remains untouched in the sibling `android` folder.
- Next step is to tighten gameplay parity further by tuning movement feel, removing temporary hit-zone debug overlays, and matching remaining Android rendering/details more closely.
