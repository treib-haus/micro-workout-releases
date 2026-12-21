# Micro Workout

Downloads for Micro Workout, a menu bar app for short daily workouts at your desk.
This repository holds the installers only.

## Latest version

| System | Download |
|---|---|
| macOS, Apple Silicon | [MicroWorkout-mac-arm64.dmg](https://github.com/treib-haus/micro-workout-releases/releases/latest/download/MicroWorkout-mac-arm64.dmg) |
| macOS, Intel | [MicroWorkout-mac-intel.dmg](https://github.com/treib-haus/micro-workout-releases/releases/latest/download/MicroWorkout-mac-intel.dmg) |
| Windows | [MicroWorkout-windows-x64-setup.exe](https://github.com/treib-haus/micro-workout-releases/releases/latest/download/MicroWorkout-windows-x64-setup.exe) |
| Linux, Debian and Ubuntu | [MicroWorkout-linux-x64.deb](https://github.com/treib-haus/micro-workout-releases/releases/latest/download/MicroWorkout-linux-x64.deb) |
| Linux, Fedora | [MicroWorkout-linux-x64.rpm](https://github.com/treib-haus/micro-workout-releases/releases/latest/download/MicroWorkout-linux-x64.rpm) |
| Linux, AppImage | [MicroWorkout-linux-x64.AppImage](https://github.com/treib-haus/micro-workout-releases/releases/latest/download/MicroWorkout-linux-x64.AppImage) |

All versions are on the [releases page](https://github.com/treib-haus/micro-workout-releases/releases).

## First start

The app is not signed yet, so the system warns on first start.

- **macOS:** move the app to Applications, then run this once in Terminal and open it normally:

  ```sh
  xattr -dr com.apple.quarantine "/Applications/Micro Workout.app"
  ```

- **Windows:** in the SmartScreen dialog choose "More info", then "Run anyway".
