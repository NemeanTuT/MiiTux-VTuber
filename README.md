# MiiTux VTuber

I wanted to use my own Tomodachi Mii as a VTuber, so I made MiiTux. It works with classic Wii Miis and compatible rigged Tomodachi Life avatars, with webcam face tracking, microphone lip-sync, emotes and OBS integration.

Everything runs locally. No accounts, and no uploading your avatars anywhere.

**It's free, open source, and I will NEVER charge for this.**

## Download

| Linux x86-64 | Windows x64 |
| --- | --- |
| [⬇ Download AppImage](https://github.com/NemeanTuT/MiiTux-VTuber/releases/download/v1.0.0-beta.3-guides.1/MiiTux-VTuber.AppImage) | [⬇ Download Windows ZIP](https://github.com/NemeanTuT/MiiTux-VTuber/releases/download/v1.0.0-beta.3-guides.1/MiiTux-VTuber-Windows-x64-Bundled-Tutorial.zip) |

[All downloads and source code](https://github.com/NemeanTuT/MiiTux-VTuber/releases/tag/v1.0.0-beta.3-guides.1)

On Linux, mark the AppImage executable and open it. If mounting fails, run it with `--appimage-extract-and-run`. On Windows, extract the ZIP before running the app.

## First-time setup

You only need the resources for the kind of Mii you're using:

- **Classic Wii Miis:** Select your own `AFLResHigh_2_3.dat` in Assets. This supplies the classic Mii models and textures.
- **Tomodachi Life:** Use a rigged GLB from [Universal Converter](https://github.com/NemeanTuT/MiiTux-Universal-Converter). The DAT isn't required for these avatars. If you want the original idle animations and emotes, provide your own uncompressed `AnimationProduct.bfres`.

Nintendo's original game resources and personal saves aren't included with MiiTux. Use your own lawfully obtained copies.

## Getting your Mii into the app

For classic Miis, import a compatible Mii file such as `.mii`, `.miigx`, `.ffsd` or `.charinfo`.

For Tomodachi avatars:

1. Open your resident in Universal Converter and customize them however you like.
2. Export the GLB using **All 10 variants** for the facial expressions.
3. In MiiTux VTuber, click **Add Avatar**, choose your model, and save it to your library.

Open the avatar, set your camera and mic under Tracking and Microphone, then start tracking. You can choose emotes, attach compatible props, and change your scene as well. Nemean and Esmae will walk you through the tutorial if you need help.

## Using MiiTux with OBS

1. In the studio, start **Browser Source** and copy the local URL.
2. Add a **Browser** source in OBS, paste the URL, and set the resolution and FPS to match MiiTux.
3. Enable transparent output if you want your Mii over your gameplay.

> Use **Hide Preview** for better performance while streaming. Tracking and OBS will keep running.

## Windows and Linux

Linux was tested on CachyOS. For Windows, run `MiiTux-VTuber.exe` from the extracted folder. You'll need WebView2 and permission to use your camera and microphone. Windows is an unsigned experimental beta; more hardware testing is still needed.

Will it work on every Linux distro? Sheesh, heck if I know. If something doesn't work, let me know so I can fix it.

## Feedback

[Open an issue](https://github.com/NemeanTuT/MiiTux-VTuber/issues) if you run into a bug, or check out the [full setup guide](USER-GUIDE.md) if you need help.

## Building from source

If you're a developer, the corresponding Linux and Windows source ZIPs are available with the [release](https://github.com/NemeanTuT/MiiTux-VTuber/releases/tag/v1.0.0-beta.3-guides.1). The archives include build instructions and dependency requirements. Regular users only need the app download.

## License and credits

The classic Wii Mii side is based on the original MiiTuber project by [3weeksbuilding](https://github.com/njiedev/miituber). The Tomodachi Life support and Universal Converter are my own work (Nemean).

MiiTux VTuber uses the AGPL-3.0 license. Full credits to the Mii research community and third-party libraries are in the user guide and source packages.

This is a fan project and isn't affiliated with Nintendo.
