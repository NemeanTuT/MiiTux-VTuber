# MiiTux VTuber

MiiTux is a standalone Linux VTuber application for classic Mii avatars and rigged Tomodachi Life: Living the Dream avatars. It uses your webcam for face tracking, your microphone for lip-sync, and a local OBS Browser Source for streaming or recording.

**Current build:** [1.0 Beta (1.0.0-beta.1)](https://github.com/bryanmendoza04192000-source/MiiTux-VTuber/releases/tag/v1.0.0-beta.1), Linux x86-64.

**Beta notice:** This is the first public beta, not a stable release. Bugs and compatibility issues may occur. The rebuilt AppImage launched on CachyOS and all 156 frontend tests passed. The prior public candidate verified local resource imports and a ten-expression GLB; physical webcam, microphone, and OBS were tested on the earlier local build. Other distributions and physical-device performance have not yet been verified with this exact beta.

## 1. Download and launch

Download `MiiTux-VTuber.AppImage` from the Releases section. You do not need to install the original Windows MiiTuber app, Python, Node.js or Rust to run this AppImage.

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

1. Prepare your own compatible rigged Tomodachi GLB using a tool available to you. The converter is not distributed here.
2. If using a compatible converter, export all ten facial expression variants.
3. Open MiiTux VTuber, choose **Add Avatar**, and select the exported `.glb`.
4. Save it, then open the avatar from your library.
5. For original idle animations and emotes, open **Assets** and choose your decompressed `AnimationProduct.bfres` (not the `.zs` archive). Reopen the avatar after installing the resource.

A Tomodachi GLB does not require the Wii DAT file. A GLB exported with only one expression may support head tracking but not full facial expression switching. For face tracking and speech expressions, use the ten-variant export.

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
- **The face does not move:** check the camera setting and make an **All 10 variants** export for Tomodachi avatars.
- **The mouth is not moving:** select the right microphone, press Start, select a microphone-controlled Mouth source, and adjust gain/calibration.
- **OBS shows a blank avatar:** restart using **Compatibility (image)**, copy the URL again, and check that MiiTux remains open with an avatar selected.
- **An AppImage won't start:** verify that it is executable, that you are on x86-64 Linux, and try extract-and-run above.

## Public build and source

The GitHub release contains the application AppImage, the matching source archive, and SHA-256 checksums. Original game files, personal saves, extracted face textures, prepacked legacy animation tracks and timed expression data are not bundled. The optional legacy compatibility JSON can be imported under **Assets** if you generate it from your own local game resources; it is not needed for modern ten-variant GLBs. Tutorial audio is omitted from this public release.

## Credits and distribution

MiiTux is a Linux adaptation of [MiiTuber by Mohammed Njie](https://github.com/njiedev/miituber). Additional credits include [FFL.js by Arian Kordi](https://github.com/ariankordi/FFL.js), [MiiJS](https://github.com/Stewared/MiiJS), [FFL decompilation by AboodXD](https://github.com/aboood40091/ffl), [Mii Creator by kat21](https://mii.nxw.pw), and Google MediaPipe Face Landmarker. Keep the original project credits and AGPL-3.0-only license with the corresponding source when distributing the AppImage. Third-party notices must also be retained.

This is an independent fan project and is not affiliated with Nintendo. Mii, amiibo and Tomodachi Life are trademarks of their respective owners.
