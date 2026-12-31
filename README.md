# AtherX Studio for Android — source project v0.2.0

AtherX-branded, offline-first Android Studio project. This is a standalone mobile 3D scene-editor prototype; it does **not** run Windows Roblox Studio, and it does not yet include Roblox's proprietary engine or a Luau virtual machine.

## Implemented
- Native Android Kotlin host activity with a bundled offline WebView editor.
- Custom WebGL renderer (no CDN or runtime network dependency) for a perspective 3D workspace, ground grid, cube parts and sphere meshes.
- Orbit camera with touch drag and wheel zoom; tap-to-select object approximation.
- Part, Sphere, Spawn and Light scene objects.
- Position, scale, color, rotation, material metadata, anchored flag, duplicate and delete.
- Explorer, properties and script-draft panels.
- Undo/redo history, periodic autosave, save on app background, local project recovery.
- Project JSON export and import (use the Export button; import is available by context-menu/right-click on Export in this prototype).
- Dark AtherX styling and responsive mobile/desktop layout.

## Not implemented / important limitations
- Luau scripts are text drafts only; no execution runtime is bundled.
- Physics, terrain sculpting, asset marketplace, multiplayer, Roblox publishing and Roblox Studio compatibility are not implemented.
- The WebGL editor is a lightweight custom scene editor, not a complete game engine.

## Build APK
Requires Android Studio, JDK 17, Android SDK Platform 35 and Android Gradle Plugin 8.7.3. Open this folder in Android Studio, allow Gradle sync, then choose **Build → Build Bundle(s) / APK(s) → Build APK(s)**. The debug APK will be at `app/build/outputs/apk/debug/app-debug.apk`.

Command line (once Gradle and Android SDK are installed):

```bash
gradle assembleDebug
```

No Android SDK or Gradle distribution is bundled in this archive. This environment did not have an Android SDK/Gradle installation or network access, so an APK could not be compiled or signed here. The source project is not itself an APK.
