# Fish Fighters

A horizontal tower-defense game in the spirit of *The Battle Cats*, for PC and Android, built in C++20 on a custom 2D engine (SFML 3) with its own level editor.

- **Play it:** playable demo on [itch.io](https://najimandroid.itch.io/fish-fighters) (Windows and Android).
- **How it's built:** architecture, design decisions and tools on my [portfolio page](https://najimandroid.github.io/projects/fishfighters/).

---

## About the project

- **Genre:** horizontal tower defense, mobile-first (touch controls, phone layout)
- **Technology:** C++20, SFML 3, Dear ImGui, CMake
- **Platforms:** Windows, Android (arm64)
- **Status:** playable demo, complete in features; more stages, units and enemies to come in updates
- **Made by:** Najim Bakkali, solo

The project was built in two phases:

1. **Prototype (Jul – Nov 2025):** written by hand, without AI, to learn how to architect a game without an engine. Its code is frozen in the [v0.1.0-prototype release](https://github.com/Najimandroid/Fish_Fighters/releases/tag/v0.1.0-prototype).
2. **Product (since Nov 2026):** this branch. It keeps the prototype's architecture and adds FishEditor, the Android build, the new UI and the content. Most of the new code was written with AI assistants; I set the design and architecture, and review and test every change.

## What's in this repository

| Folder | Content |
|---|---|
| `src/` | The game and its engine layer: `core`, `data`, `audio`, `uis`, `debug`, `utils` |
| `src/editor/` | FishEditor, the standalone data editor (units, enemies, stages, chapters, saves, validator) |
| `game_data/` | The game's JSON data: units, enemies, stages, chapters, statuses, backgrounds |
| `assets/` | Sprites, sounds and music |
| `android/`, `tools/android/` | Android manifest and build script |
| `external/` | Third-party libraries: SFML 3, Dear ImGui, ImGui-SFML, nlohmann/json, tweeny |

---

## Building from source

### Windows

Requirements: Git, CMake 3.15+, a C++20 compiler.

```bash
git clone https://github.com/Najimandroid/Fish_Fighters.git
cd Fish_Fighters
cmake -S . -B build
cmake --build build --config Release
```

This builds two programs in `build/Release`: `Fish_Fighters.exe` (the game) and `FishEditor.exe` (the editor).

Option: `-DFISH_MOBILE_PREVIEW=ON` builds the PC game with the phone layout and touch-style controls.

### Android

`tools/android/android.js` (Node.js) builds SFML for Android, the game and the APK, and installs it on a plugged-in phone:

```bash
node tools/android/android.js sfml            # once: SFML 3 for Android
node tools/android/android.js all release     # build + APK + install
```

It needs the Android SDK and NDK, a JDK, CMake and Ninja (see the top of the script for the environment variables).

---

## The prototype (v0.1.0)

The hand-written prototype is still downloadable for Windows from its [release page](https://github.com/Najimandroid/Fish_Fighters/releases/tag/v0.1.0-prototype), with a second build that enables the in-game debug tools (frame stepping, stage loading, unit/enemy spawning, hitboxes).
