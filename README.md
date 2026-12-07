# Medieval Library of Hispanic Literature (IRISH VR)

A VR serious game for Meta Quest set in a medieval Toledo scriptorium. You play a scribe of the Toledo School of Translators (12th–15th centuries) and have **3 minutes** to find four masterpieces of medieval Spanish literature, carry them across the room and place them on the central reading lectern:

1. *Cantar de mio Cid*
2. *Coplas a la muerte de su padre* (Jorge Manrique)
3. *Libro de buen amor* (Arcipreste de Hita)
4. *Romancero Viejo*

Collect all four before the timer hits 00:00 to win. Otherwise, the room closes and you can try again.

> Course project for *213043_2 Virtual Reality*, Multimedia Engineering, UNAD (Cali, Colombia).
> Author: Juan Carlos Solano Navarro.

- Showcase (itch.io): https://xuanesk.itch.io/medieval-library-of-hispanic-literature-irish-vr
- Demo video: https://www.youtube.com/watch?v=T2qnjkyaau8
- Quest test video: https://www.youtube.com/watch?v=OHR6t1KUa_s

## Technologies used

| Area | Technology |
|---|---|
| Engine | Unity 6 (editor build `6000.5.9f1`) with the Universal Render Pipeline (URP) |
| Interaction | XR Interaction Toolkit 3.5.1 (XRI) |
| XR runtime | OpenXR (Meta Quest support) |
| Target device | Meta Quest (Android) |
| UI | World Space Canvas, TextMeshPro, `TrackedDeviceGraphicRaycaster` |
| Language | C# |
| AI assistant | Google Antigravity (see below) |

> Note: the project brief mentions Unity 6.3 and the Meta Quest SDK. The editor title bar in our recordings shows Unity 6.5 (`6000.5.9f1`). Update this table to the exact versions in `ProjectSettings/ProjectVersion.txt` and `Packages/manifest.json` before submitting.

## Gameplay and interactions

| Mechanic | Implementation |
|---|---|
| Grab / Release | `XRCollectibleManuscript.cs` extends `XRGrabInteractable`; released objects fall with physics |
| Snap Zone | 4 independent `XRSocketInteractor` bays (`Slot_1`–`Slot_4`) on the lectern, driven by `SnapZoneReceiver.cs` |
| Trigger | Delivering a codex sets `isCollected = true`, updates the counter (`Codices: X / 4`) and checks the win condition |
| Feedback | Spatial leather/page sounds, victory and defeat bells, ambient music, golden dust particles that glow while holding a manuscript |
| Game state | `GameManagerVR.cs`: Menu → Playing → Victory / GameOver, 180 s countdown (MM:SS) |
| UI | World Space menu, HUD, victory and game-over panels; result panel is placed 2 m in front of the player via `PositionCanvasInFrontOfPlayer()` |
| Comfort | Parabolic teleportation + 45° snap turn to reduce motion sickness |

## How to build and install the APK

### Option A: install the prebuilt APK

1. Download `BibliotecaMedieval_VR.apk` (about 126 MB) from the release or the Drive link: `[PASTE LINK]`.
2. Enable **Developer Mode** on your Quest from the Meta Horizon phone app.
3. Connect the headset to your computer by USB and accept the debugging prompt inside the headset.
4. Install with [ADB](https://developer.android.com/tools/adb):
   ```bash
   adb install -r BibliotecaMedieval_VR.apk
   ```
   (Alternatively, use SideQuest.)
5. Launch the app from **Library → Unknown Sources** in the headset.

### Option B: build from source

1. Install Unity 6 with the **Android Build Support** module (OpenJDK and Android SDK & NDK Tools).
2. Open the project folder in Unity Hub and let packages resolve.
3. Open **File → Build Profiles**, select **Android** and click *Switch Platform*.
4. In **Project Settings → XR Plug-in Management → Android**, enable **OpenXR** and add the **Meta Quest Support** feature group.
5. In **Project Settings → Player → Other Settings**: Scripting Backend = **IL2CPP**, Target Architectures = **ARM64**, Minimum API Level as required by your Quest model.
6. In **Player → Publishing Settings**, create or select a **keystore** and key alias to sign the APK (keep the keystore and passwords out of the repository).
7. Open `Assets/Scenes/MedievalLibrary.unity` (check the exact scene name in the project), then **Build** to produce the `.apk`.
8. Install with `adb install -r <file>.apk`.

### Performance target

The target is a stable **72 fps or more** on Quest. `[ADD MEASURED FPS AND TOOL, e.g. OVR Metrics Tool]`

## Known issues and future improvements

**Known issues**

- Single room and a fixed 3-minute timer: limited replayability.
- The credits panel does not yet name the design author and course tutor.
- Editor console warnings remain: haptics on the simulated controller, and a Unicode glyph not found in the TextMeshPro font asset.
- Frame rate on device has not been profiled with a dedicated tool yet.

**Future improvements**

- Measure and optimize performance: baked lighting, static batching, fewer real-time point lights and particles.
- Add a "guardian monk" that chases the player, plus progressive levels and an end-of-run "level up" screen.
- Comfort options: seated mode, smooth/snap turn selector, vignette while moving.
- Short in-game information about each literary work when it is collected.

## AI tools used (declaration summary)

- **Tool:** Google Antigravity (AI coding assistant).
- **Used for:** first drafts of C# scripts (`XRCollectibleManuscript.cs`, `GameManagerVR.cs`, `BillboardLookAtPlayer.cs`), Canvas/World Space debugging, altar redesign with 4 sockets, `PositionCanvasInFrontOfPlayer()`, and generation of the victory sound effect.
- **Human work:** I reviewed and edited all generated code (changes are marked with `// Modified`), fixed the CS0118 namespace conflict, adjusted spawn positions to the real table colliders, designed the scene, and tested everything in the XR Device Simulator and on a Meta Quest headset.
- **Verification:** Play Mode testing in the editor, on-device testing, and a debugging log of the 6 issues found and fixed.
- **Prompts:** the four main prompts are documented in the course report (Phase 3).

## License

`[CHOOSE A LICENSE, e.g. MIT for code. Check the licenses of any third-party assets, fonts and audio before publishing.]`
