# PHYSICS MIND 3D

A Godot 4 Android-ready 3D physics puzzle prototype with **exactly 10 missions**.

## Included
- 10 missions only (no 100-level system)
- Touch/mouse drawing that creates solid 3D physics segments
- Rigid-body ball, gravity, collisions, goal trigger
- Three-star mission ratings
- Sequential mission unlocking
- Local progress save (`user://physics_mind_3d_save.json`)
- Mission select, restart and next mission controls

## Open and run
1. Install Godot 4.2 or newer.
2. Open `project.godot` in Godot Project Manager.
3. Press F6/F5 to run the project.

## Android APK export
1. In Godot, install the matching export templates (Editor > Manage Export Templates).
2. Install Android build prerequisites (Android SDK, OpenJDK 17) and configure them in Editor Settings > Export > Android.
3. Project > Export > Add Android preset.
4. Set package name (for example `com.pocstory.physicsmind3d`), enable arm64-v8a, then export APK.

## Controls
- Touch and drag (or left mouse drag) in the play area to draw a solid line.
- Release to create the physics surface.
- Restart to retry; Missions to select unlocked missions; Next Mission after completing a mission.

## Notes
This is a source project, not a precompiled APK. The runtime physics and mission layouts should be play-tested in Godot on target Android devices and tuned if needed. The ten puzzle layouts are distinct starting challenges; a human playtest pass is recommended to verify each has a satisfying intended solution and to adjust difficulty.
