<div align="center">

<img src="assets/images/cover.jpg" width="640" alt="Gun Godz Android Port Cover">

<img src="assets/branding/gungodz-banner.svg" width="900" alt="Gun Godz Android Port Banner">

# Gun Godz — Android Port

### The original Vlambeer FPS now running natively on Android with the original runner and full touch controls

[![Android](https://img.shields.io/badge/Android-5.0%2B%20API%2021%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)
[![Version](https://img.shields.io/badge/Version-1.0.7-gold?style=for-the-badge)](#)
[![ABI](https://img.shields.io/badge/ABI-arm64--v8a%20%2F%20armeabi--v7a-blue?style=for-the-badge)](#)
[![Original Game](https://img.shields.io/badge/Original-Vlambeer-red?style=for-the-badge)](#)
[![Port By](https://img.shields.io/badge/Port%20By-The%20Soim-orange?style=for-the-badge)](https://t.me/thesoim)

[![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](#)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![GML](https://img.shields.io/badge/GML-GameMaker%20Language-black?style=for-the-badge)](#)
[![Gradle](https://img.shields.io/badge/Gradle-02303A?style=for-the-badge&logo=gradle&logoColor=white)](#)
[![JNI](https://img.shields.io/badge/JNI-Native%20Interface-blue?style=for-the-badge)](#)

</div>

## About the Game

Gun Godz is the fast and brutal first person shooter from Vlambeer set inside a cursed temple filled with cultists and monsters guarding an ancient statue of a god holding a gun and you descend level by level through dark corridors and deadly rooms using pistols and rifles and a knife while every fight pushes you deeper toward the final confrontation with the god and this Android port runs the original game data with the original YoYo Games runner so the graphics and the music and the gameplay stay exactly as the original creators intended with no change to the game content

## Screenshots

<div align="center">
<img src="assets/images/screenshot-1.png" width="800" alt="Gun Godz gameplay corridor">
<br>
<img src="assets/images/screenshot-2.png" width="800" alt="Gun Godz boss fight">
<br>
<img src="assets/images/screenshot-3.png" width="800" alt="Gun Godz combat">
</div>

## Android Port Features

- Native Android build running the original libyoyo.so runner with the original game.droid data and all original music with no emulator and no wrapper
- Full touch controls with a floating movement stick on the left side and drag to look aiming on the right side in a modern mobile shooter style
- Four dedicated weapon buttons matching the in game weapon keys from 1 to 4 plus a fire button and a knife button and a pause button
- Full multi touch support so you can move and aim and shoot at the same time with no conflict between your fingers
- Full gamepad support for wired and Bluetooth controllers with completely separate input paths for touch and gamepad and keyboard
- Complete settings screen for frame rate limit and render resolution and touch opacity and button size and vibration with every choice saved automatically
- Correct and stable game speed locked at 60 FPS on 90 Hz and 120 Hz screens with no speed up and no stretched image and no cropped health and ammo HUD
- Professional main menu overlay with a Settings button and a Port Credits button and a direct link to the porter Telegram channel

## Controls

| Action | Touch | Gamepad | Keyboard |
|---|---|---|---|
| Move | Left floating stick | Left stick or D Pad | WASD keys |
| Look | Drag on the right side of the screen | Right stick | Mouse |
| Shoot | Cartridge button | A or R1 or R2 or RT | Left mouse button |
| Knife | Knife button | B or L1 or L2 or LT | Space |
| Weapons 1 to 4 | Four weapon buttons | X and Y buttons | Number keys 1 to 4 |
| Pause and Back | Pause button | Start and Select | Esc |

## Installation

1. Download the latest APK from the Releases section of this repository
2. Allow installation from unknown sources if your device asks for it
3. Install the APK and launch Gun Godz from your app drawer
4. Play in landscape orientation for the best possible experience

## Requirements

- Android 5.0 or newer with API 21 or higher
- ARM64 or ARMv7 processor with OpenGL ES 2.0 support
- Around 50 MB of free storage space for the app and its data

## Build from Source

```bash
git clone https://github.com/Thesoim/Gun-Godz.git
cd Gun-Godz
./gradlew assembleDebug
```

The debug APK will be created at app/build/outputs/apk/debug/app-debug.apk and the release APK will be created at app/build/outputs/apk/release/app-release.apk and you can also open the project directly in Android Studio Hedgehog or newer

## Programming Languages and Technologies

<div align="center">

[![Java](https://img.shields.io/badge/Java%208-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)](#)
[![Python](https://img.shields.io/badge/Python%203-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![GML](https://img.shields.io/badge/GML-GameMaker%20Language-black?style=for-the-badge)](#)
[![Gradle](https://img.shields.io/badge/Gradle%208.7-02303A?style=for-the-badge&logo=gradle&logoColor=white)](#)
[![XML](https://img.shields.io/badge/XML-Android%20Resources-green?style=for-the-badge)](#)
[![JNI](https://img.shields.io/badge/JNI%20%2F%20NDK-3DDC84?style=for-the-badge&logo=android&logoColor=white)](#)

</div>

| Language | Role in This Project |
|---|---|
| **Java 8** | The main Android application language with 16 source files and around 1955 lines covering the activity and the touch controls and the settings screen and the gamepad input and the menu overlay and the pixel interface |
| **Python 3** | Porting and research tools with three scripts for ASTC texture decoding and GameMaker bytecode analysis and ARM64 disassembly used to rebuild the original game data |
| **GML** | The original GameMaker Language of Gun Godz recovered from the game bytecode and analyzed to understand the camera movement and the weapon keys and the menu flow |
| **Gradle** | Android build system with the Gradle 8.7 wrapper and the Android Gradle Plugin 8.5.2 for building the debug and release APK files |
| **XML** | Android manifest and resource files for permissions and landscape orientation and styles and launcher icons |
| **JNI and Native C** | The Java Native Interface bridge between Java and the original arm64-v8a and armeabi-v7a runner libraries libyoyo.so and libc++_shared.so |
| **OpenGL ES** | Graphics API used by the Android surface with ES 3.0 support and an ES 2.0 fallback for the original game rendering |

## Project Structure

| Path | Description |
|---|---|
| `app/src/main/java/thesoim/gungodz/` | Android host with touch controls and settings and gamepad input |
| `app/src/main/java/com/yoyogames/runner/` | Java bridge required by the original runner library |
| `app/src/main/assets/` | Original game data game.droid and all music tracks |
| `app/src/main/jniLibs/` | Original runner libraries for arm64-v8a and armeabi-v7a |
| `docs/PORTING_REPORT.md` | Full porting report with every revision and known limitation |
| `docs/tests/` | Touch and camera control tests |
| `assets/images/` | Cover art and gameplay screenshots used on this page |
| `assets/branding/` | Professional repository banner in SVG format |

## Technical Notes

This port is not an emulator and it is not a wrapper because the original GameMaker Studio 1.4 runner and the original game data are used exactly as they are inside a real native Android application with a Java host built completely from scratch and all 72 runner callback names and signatures were recovered directly from the runner binary with no guessing and the missing ASTC textures from the original package were fully decoded and rebuilt into the game data so the game renders with its real pixel art instead of placeholder colored blocks and the camera spinning bug on touch devices was traced to the empty Android mouse set function in the runner and fixed with a dedicated look mapper that keeps the camera perfectly still when you are not touching the screen

## Credits

- Original game Gun Godz by Vlambeer presented by Vlambeer and Venus Patrol
- Android port by The Soim
- Telegram channel https://t.me/thesoim

## License

The original Gun Godz game data and runner libraries belong to their rightful owners and they are included here only for preservation of this non commercial fan port and the distribution permission letter from Vlambeer is preserved in docs/LICENSE.GUNGODZ.txt and the LLVM libc++ and gmloader license notices are also kept in the docs folder and please support the original creators by owning Gun Godz on Steam
