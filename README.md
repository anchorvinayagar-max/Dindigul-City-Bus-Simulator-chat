# Dindigul City Bus Simulator

A Godot-based 3D city bus simulator project inspired by Dindigul, Tamil Nadu, India.

> **Project status:** Development / Release Candidate. The repository contains Godot source files and supporting modules. A verified Android APK is not included yet. Features and compatibility must be tested in the Godot Editor before being described as complete.

## Project goals

- Drive a city bus in a Dindigul-inspired environment.
- Support passenger pickup and drop-off gameplay.
- Add AI traffic and traffic signals.
- Include changing weather and day/night conditions.
- Develop career missions, rewards, and garage customization.
- Provide Android-friendly touch controls.
- Prepare an Android APK for installation and testing.

## Built with

- **Engine:** Godot Engine 4.x (project currently intended for Godot 4.8)
- **Language:** GDScript
- **Target platform:** Android
- **Project format:** Godot project (`project.godot`)

## Getting started

1. Download or clone this repository.
2. Extract the ZIP if you downloaded a ZIP archive.
3. Open Godot 4.8 or a compatible Godot 4.x editor.
4. Select **Import** and choose the folder containing `project.godot`.
5. Open the project and allow Godot to import assets.
6. Run the project using **Play Project**.

If the project reports errors, open the **Debugger → Errors** panel and copy the complete error text when reporting the issue.

## Android export

An Android APK can be exported only after the project runs correctly and the Android export templates, Android SDK, Java/JDK, and export preset are configured.

1. Install the matching Godot export templates.
2. Configure the Android SDK and Java/JDK paths in Godot Editor settings.
3. Open **Project → Export**.
4. Select the Android preset.
5. Configure the package name, version, app icon, and signing settings.
6. Export a debug APK for testing.
7. Install and test it on an Android device.
8. Create a signed release APK/AAB only after testing.

**Note:** Do not publish an APK as a working release until it has been successfully exported, installed, and tested on a device.

## Repository structure

The exact contents may change as development continues. Main folders include:

- `scenes/` — Godot scenes.
- `scripts/` — Main gameplay scripts.
- `addons/modules/` — Feature modules such as passenger, traffic, environment, game experience, and mobile controls.
- `source_history/` — Earlier source snapshots retained for reference.
- `tools/` — Development and smoke-test helper scripts.
- `project.godot` — Godot project configuration.
- `export_presets.cfg` — Export preset configuration, where present.

## Current development status

| Area | Status |
|---|---|
| Godot source project | Included |
| Main bus and driving systems | Under development / requires editor testing |
| Passenger system | Module source included; integration requires testing |
| Traffic AI | Module source included; integration requires testing |
| Weather and day/night | Module source included; integration requires testing |
| Career mode | Requires implementation/integration validation |
| Android touch controls | Source included; device testing required |
| Android export | Configuration/preparation only |
| Verified APK | Not yet available |

## Contributing / reporting issues

When reporting a bug, include:

- Godot version and Android device model.
- The exact error text from the Debugger.
- Steps to reproduce the issue.
- A screenshot only if the error text cannot be copied.

Please do not report an untested feature as completed.

## License

No license has been specified yet. Unless a license file is added, all rights are reserved by the project owner. Do not redistribute or reuse the source as open-source software without permission.

## Disclaimer

This is an independent fan-made simulation project. It is not affiliated with or endorsed by TNSTC, the Government of Tamil Nadu, or any bus manufacturer. Any real-world locations, routes, names, and visual representations are approximate unless explicitly verified.
