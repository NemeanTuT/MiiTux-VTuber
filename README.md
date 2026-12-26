# MiiTux VTuber

Hey! I wanted to use my own Tomodachi Mii on Linux, so I made MiiTux. It’s a free, open-source VTuber app for classic Mii avatars and compatible rigged Tomodachi Life: Living the Dream avatars. Just use your webcam, mic and OBS.

## Choose your version

| Platform | Download app | Source |
| --- | --- | --- |
| **Linux x86-64** | [**Download for Linux (.AppImage)**](https://github.com/NemeanTuT/MiiTux-VTuber/releases/download/v1.0.0-beta.3-guides.1/MiiTux-VTuber.AppImage) | [Linux source ZIP](https://github.com/NemeanTuT/MiiTux-VTuber/releases/download/v1.0.0-beta.3-guides.1/MiiTux-VTuber-Source.zip) |
| **Windows x64 (experimental)** | [**Download for Windows (.zip)**](https://github.com/NemeanTuT/MiiTux-VTuber/releases/download/v1.0.0-beta.3-guides.1/MiiTux-VTuber-Windows-x64-Bundled-Tutorial.zip) | [Windows source ZIP](https://github.com/NemeanTuT/MiiTux-VTuber/releases/download/v1.0.0-beta.3-guides.1/MiiTux-VTuber-Windows-Bundled-Tutorial-Source.zip) |

[Release notes and all downloads](https://github.com/NemeanTuT/MiiTux-VTuber/releases/tag/v1.0.0-beta.3-guides.1) · Version `1.0.0-beta.3` (guide hotfix).

Both versions have Nemean and Esmae built in. No original DAT, BFRES or personal saves are included.

**Linux build:** 1.0.0-beta.3 Linux x86-64 (public beta). The guide hotfix (release revision guides.1) retains app version 1.0.0-beta.3, passed 167 tests and launched with a clean profile on CachyOS. Camera, microphone and OBS were tested on the earlier local build. Performance on other devices and distributions is not yet verified with this exact public beta.

## Guide hotfix (December 26, 2026)

- Nemean and Esmae’s original animated guide assets are bundled in both Linux and Windows builds. No separate local guide cache is required. Illustrated fallback remains available if a bundled guide cannot load. Original Nintendo game source archives and personal saves are not included.

## Previous update (December 25, 2026)

**Beta 3:** Updated the application icon to the black OBS-free design. No changes to the feature set or setup requirements.

Earlier Beta 2 improvements:

- The studio tutorial waits until the avatar and guide resources are ready. Nemean and Esmae introduce the Hide Preview performance tip in a two-character conversation, with slower text and longer natural pauses.
- Both guides speak with original, soft retro 8-bit text sounds: lower pitch for Nemean and higher pitch for Esmae, synchronized with their dialogue.
- Textured custom GLB props no longer wash out from the detected excessive neutral emission. This correction also applies to previously imported avatars and the direct OBS Browser Source renderer. Real mapped and colored emission remains supported.
- For older exports with dark effects-layer patches, use the latest Model to GLB or Universal Converter to produce a new GLB and import it again.

The rendered Nemean and Esmae tutorial portraits and animation sheets are bundled; they are rendered images, not raw Nintendo source model or animation archives. Illustrated fallbacks are used only if a bundled image is missing or unreadable. For older avatars, optional legacy compatibility requires your own locally generated resources. Modern All 10 variants GLBs and the original user-supplied BFRES are recommended.

MiiTux is in beta. Some avatars, advanced materials, tracking devices and graphics configurations may still have issues.

### Windows x64 (experimental)

Open the current release page and download the Windows x64 ZIP. Extract the whole archive and launch `MiiTux-VTuber.exe`. Windows WebView2 and camera/microphone permissions are required. The native Windows build has the animated guides embedded; the frontend passed 167 tests. Native Windows hardware and GUI testing of this hotfix remain pending. The build is unsigned.

## 1. Download and launch on Linux

Grab `MiiTux-VTuber.AppImage` from the [current release page](https://github.com/NemeanTuT/MiiTux-VTuber/releases/tag/v1.0.0-beta.3-guides.1). You do not need to install the original Windows MiiTuber app, Python, Node.js or Rust to run this AppImage.

- Right-click the AppImage, open **Properties → Permissions**, and enable **Is executable** (wording varies by desktop).
- Double-click it to launch.
- Alternatively, open a terminal in the download folder:

```bash
chmod +x MiiTux-VTuber.AppImage
./MiiTux-VTuber.AppImage
```

If your system cannot mount AppImages, try:

```bash
./MiiTux-VTuber.AppImage --appimage-extract-and-run
```

You only need a webcam for camera tracking, a microphone for voice-driven lips, and OBS if you want to stream or record.

## 2. Choose your avatar type

The two avatar types use different resources. You only need the ones relevant to your avatar.

| File | What it does | Required? |
| --- | --- | --- |
| `AFLResHigh_2_3.dat` | Provides classic Mii models and textures. | Only for classic Wii-style Miis. |
| `AnimationProduct.bfres` | Supplies original Tomodachi idle animations and emotes. | Optional for Tomodachi GLBs; required for original idle/emote animations. |
| Individual Mii file or rigged `.glb` | Your actual avatar. | Yes, one per avatar. |

These original game resources are not bundled in the AppImage. Use your own lawfully obtained copies. Do not put game resource files or personal saves in public releases.

### Classic Mii (Wii-style)

1. Open **Assets** and choose your uncompressed `AFLResHigh_2_3.dat` file under the Wii / classic Mii section.
2. Select **Add Avatar** and choose an individual Mii export (for example, `.mii`, `.miigx`, `.charinfo`, or `.ffsd`).
3. Name it, select **Save Avatar**, and click the new avatar in the library to enter the studio.

### Tomodachi Life: Living the Dream

1. Open the [separate MiiTux Universal Converter](https://github.com/NemeanTuT/MiiTux-Universal-Converter) with your own `Mii.sav`.
2. Choose your resident, select **All 10 variants**, and click **Export GLB**.
3. Open MiiTux VTuber, choose **Add Avatar**, and select the exported `.glb`.
4. Save it, then open the avatar from your library.
5. For original idle animations and emotes, open **Assets** and choose your decompressed `AnimationProduct.bfres` (not the `.zs` archive). Reopen the avatar after installing the resource.

Want to add a custom prop? The Universal Converter includes **Model to GLB**. Import a supported 3D model or ZIP, preview it, export a GLB, then attach it to your Mii before exporting the avatar.

A Tomodachi GLB does not require the Wii DAT file. A GLB exported with only one expression may support head tracking but not full facial expression switching. For face tracking and speech expressions, use the ten-variant export.

#### Obtain the optional animation file on CachyOS Linux

From your own lawfully obtained, matching extracted RomFS, locate `Model/AnimationProduct.bfres.zs`. Open a terminal in the Model folder and run (requires the Zstandard package on CachyOS):

```bash
zstd -d AnimationProduct.bfres.zs
```

Choose the resulting `AnimationProduct.bfres` in **Assets** and reopen the avatar. This is optional for GLB import and required for original idle and emote animations. The game resource is not distributed with MiiTux.

### Nemean’s guided tutorial

Click **Tutorial** in the top bar. The tutorial waits until its bundled guide frames and initial resources are ready; the studio tutorial waits until the avatar model has loaded. Nemean and Esmae explain the performance tip together at the beginning of the studio tutorial. For better performance while streaming, click **Hide Preview**: tracking and OBS Browser Source continue running without rendering the local preview. The full-body guide highlights actual library and studio controls; use Prev, Replay, the chapter list, Next or Skip. The Add Avatar dialog is import-only: create/customize Tomodachi Miis in Universal Converter. The studio tutorial finishes with Nemean explaining that the app is in beta while both guides perform different dances using the bundled guide renders. These rendered tutorial frames are bundled in the AppImage; an original illustrated fallback is displayed only if they cannot be loaded.

## 3. Start face tracking and lip-sync

1. Open an avatar in the studio.
2. Select **Tracking**, choose your camera and an available tracking frame rate, then press **Start Tracking**.
3. Look toward your camera. Your Mii should follow your head and supported expressions.
4. Open **Microphone**, select your microphone, and press **Start**. Choose **Mic only** or **Mic + camera** under **Mouth source**. Adjust gain or calibrate silence if needed.
5. Use **Stop Tracking** and the microphone **Stop** button when finished.

Tracking is handled locally. Camera and microphone compatibility depends on your Linux devices and drivers.

## 4. Add MiiTux to OBS

1. Open **OBS Browser Source settings** in MiiTux.
2. Choose an output mode:
   - **Direct 3D (GPU):** Tomodachi GLBs render inside OBS when browser WebGL is supported.
   - **Compatibility (image):** MiiTux renders the avatar and sends image frames to OBS. Use this if Direct 3D is blank or if OBS disables browser GPU acceleration. Classic Miis use compatible image output.
3. Set the resolution and target frame rate. Start with 1280 × 720 at 30 FPS, and increase if your system handles it. Actual performance depends on your hardware.
4. Enable **Transparent output** if you want the avatar over your gameplay.
5. Click **Start Browser Source**, then **Copy URL**.
6. In OBS, select **Sources → + → Browser**, create a source, and paste the local URL. Match the width, height and FPS to your MiiTux settings.
7. Keep MiiTux running. You can choose **Hide Preview** to hide the local avatar while the OBS source continues.

The Browser Source supplies the avatar image. Set up your microphone and gameplay audio separately in OBS. If you change the output mode, restart the Browser Source and copy its new URL.

## Troubleshooting

- **No classic Mii:** check that the correct uncompressed `AFLResHigh_2_3.dat` was selected in Assets.
- **Tomodachi avatar is in a T-pose:** install the matching `AnimationProduct.bfres` and reopen the avatar. The GLB alone contains a rig, but may not contain original idle animations.
- **A prop has white textures or dark patches:** restart the updated app. White material washout is corrected on import; for a broken effects overlay, regenerate the GLB in the latest converter and reimport the avatar.
- **The face does not move:** check the camera setting and make an **All 10 variants** export for Tomodachi avatars.
- **The mouth is not moving:** select the right microphone, press Start, select a microphone-controlled Mouth source, and adjust gain/calibration.
- **OBS shows a blank avatar:** restart using **Compatibility (image)**, copy the URL again, and check that MiiTux remains open with an avatar selected.
- **An AppImage won't start:** verify that it is executable, that you are on x86-64 Linux, and try extract-and-run above.

## Credits and distribution

Credit where it’s due: classic Wii Mii support is based on the original Windows version of [MiiTuber by 3weeksbuilding](https://github.com/njiedev/miituber). Tomodachi Life support and the separate [MiiTux Universal Converter](https://github.com/NemeanTuT/MiiTux-Universal-Converter) were developed independently by Nemean. Additional credits include [FFL.js by Arian Kordi](https://github.com/ariankordi/FFL.js), [MiiJS](https://github.com/Stewared/MiiJS), [FFL decompilation by AboodXD](https://github.com/aboood40091/ffl), [Mii Creator by kat21](https://mii.nxw.pw), and Google MediaPipe Face Landmarker. Keep the original project credits and AGPL-3.0-only license with the corresponding source when distributing the AppImage. Third-party notices must also be retained.

This is an independent fan project and is not affiliated with Nintendo. Mii, amiibo and Tomodachi Life are trademarks of their respective owners.

### Fit View
Use Fit View in the control deck or double-click the preview to bring the whole avatar back into frame. The preview fits its actual window shape; avatar tracking and native animations are unaffected.

Older MiiTux converter GLBs are automatically checked for shallow rear scalp/hair intersections when opened. The correction is in memory and does not change original files. New corrected converter exports are not processed a second time.
