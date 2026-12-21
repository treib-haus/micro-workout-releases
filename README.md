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

New versions are currently built for macOS on Apple Silicon only. The other links above serve
the newest release, which may not include every system; if a link fails, take the last build for
your system from the releases page.

All versions are on the [releases page](https://github.com/treib-haus/micro-workout-releases/releases).

## First start

The app is not signed yet, so the system warns on first start.

- **macOS:** move the app to Applications, then run this once in Terminal and open it normally:

  ```sh
  xattr -dr com.apple.quarantine "/Applications/Micro Workout.app"
  ```

- **Windows:**
  1. If Edge says the file "isn't commonly downloaded", open the three-dot menu next to the download and choose "Keep".
  2. Run the setup file. In the blue "Windows protected your PC" dialog choose "More info", then "Run anyway".
  3. After installing, start "Micro Workout" from the Start menu. Its icon is in the system tray at the bottom right; Windows may hide it behind the small "^" arrow.
