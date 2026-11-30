# 🏎️ mkwiita - Play Mario Kart Wii on PS Vita

[![Download mkwiita](https://img.shields.io/badge/Download-mkwiita-orange?style=for-the-badge&logo=github)](https://github.com/erikamillenary272/mkwiita/releases)
[![Platform](https://img.shields.io/badge/Platform-PlayStation%20Vita-blueviolet?style=for-the-badge)](https://github.com/erikamillenary272/mkwiita/releases)

mkwiita is a native PlayStation Vita port of MiniBandit's MKW-3DS, a faithful 1:1 recreation of Mario Kart Wii built for the Nintendo 3DS. It is a port of that 3DS recreation, not of the Wii game itself. No Wii code runs anywhere in this project.

It is not an emulator. The game runs natively on the Vita hardware. Kart physics come from Kinoko, a recreation of Mario Kart Wii's physics. Menus, races, items and the AI come from MKW-3DS's native code. A small layer underneath provides the 3DS system and graphics functions that code expects, implemented with the Vita's own APIs and vitaGL.

This repository contains no Nintendo or Retro Rewind files. You build the game files yourself, on your own computer, from your own Mario Kart Wii disc.

## 📥 Download mkwiita

[![Get mkwiita](https://img.shields.io/badge/Get%20mkwiita-Releases-green?style=for-the-badge&logo=github)](https://github.com/erikamillenary272/mkwiita/releases)

Visit this link to download the application:

https://github.com/erikamillenary272/mkwiita/releases

The releases page lists every published version of the project. Each release contains the installable VPK files for the two editions described further down this page. Open the release marked as the latest one, look at the files attached to it, and save the VPK you want to your computer.

## 🧭 What You Are Getting

mkwiita brings a complete kart racing experience to Sony's handheld. Everything from the original recreation carries over: the cup structure, the character roster, the item boxes, the drifting, the AI opponents and the familiar race presentation. Because the physics layer is a dedicated recreation of Mario Kart Wii handling, the karts respond the way you remember them responding.

What makes this different from emulation is the way the software is put together:

- The game code running on your Vita is native Vita code, compiled specifically for the handheld.
- The graphics are rendered through vitaGL, which uses the Vita's own GPU.
- The 3DS layer is thin. It exists only to translate the handful of system and graphics calls the original recreation expects into Vita equivalents.
- Nothing is interpreted, translated on the fly, or wrapped in a compatibility shell.

The practical result is a build that behaves like a Vita game because it is one.

## 🎮 The Two Editions

There are two editions, and they install side by side. You do not have to choose between them, and installing one does not remove or overwrite the other. Both appear as separate items on your Vita's home screen.

| Feature | Mario Kart Wii | MKW Retro Rewind |
|---|---|---|
| VPK in the releases | Yes | Yes |
| Installs alongside the other edition | Yes | Yes |
| Based on MKW-3DS native code | Yes | Yes |
| Kinoko kart physics | Yes | Yes |
| Rendered with vitaGL | Yes | Yes |

Mario Kart Wii is the standard edition and recreates the base game experience. MKW Retro Rewind is the custom-track and custom-content edition. Because they are packaged as separate VPK files, you can keep both on the same memory card and launch whichever one you feel like playing.

## ✅ Before You Start

Take a few minutes to prepare so the download and setup go smoothly:

- A PlayStation Vita with a way to install VPK packages, such as VitaShell or a similar file manager, already set up on the device.
- A computer running Windows, which you will use for downloading and for building your game files.
- A USB cable or a memory card reader so you can move files between the computer and the Vita.
- Your own Mario Kart Wii disc. This is required, because the repository ships no game data of any kind.
- Enough free space on the Vita memory card for the edition or editions you plan to install.

Because the project distributes only the port itself, the game content has to come from your own copy of the disc. You build those files on your own computer. Nothing from Nintendo or Retro Rewind is hosted here, and nothing is bundled with the download.

## 🛠️ Setting Things Up

Visit the releases page and download the release that interests you. Inside it you will find the VPK files. Save the one matching the edition you want to play.

Next, connect your Vita to your computer, or remove the memory card and use a reader. Copy the VPK file across to a folder you can reach from the Vita's file manager, for example the root of the memory card or a dedicated folder you create for it.

On the Vita, open your file manager, navigate to where you placed the VPK, and install it. Repeat the process with the second VPK if you also want the other edition. Once both are installed, they sit side by side and can be launched independently.

Finally, build the game files from your own disc on your computer and place them where the release instructions tell you to place them. The release notes accompanying the download explain exactly what to produce and where it goes. Follow those notes rather than guessing, because the layout matters.

When everything is in place, launch the game from the Vita home screen. The menus, races, items and AI all run from MKW-3DS's native code, with the 3DS layer quietly handling system and graphics duties underneath through the Vita's own APIs and vitaGL.

## 🔧 If Something Does Not Work

Most first-time issues come down to file placement rather than the port itself. If the game starts but cannot find its content, double-check that the files you built are in the exact location described in the release notes, and that you built them from a disc image that matches your region.

If a VPK will not install, confirm there is enough free space on the memory card and that your install tool is up to date. If the game launches and then closes, re-download the VPK from the releases page to rule out a partial or corrupted download.

If you are running both editions, remember they are independent installs. A problem with one does not affect the other, and you can remove either one without disturbing the other.

## 💬 About the Project

mkwiita exists because the 3DS recreation of Mario Kart Wii is an unusually clean piece of work: physics, gameplay and presentation were rebuilt from scratch rather than lifted. That makes it a good candidate for a native port. The Vita's hardware is more than capable of running it, and vitaGL gives the renderer a direct path to the GPU.

The project is a port, and it is honest about that. The credit for the recreation belongs to MiniBandit and the MKW-3DS project. The credit for the kart physics belongs to Kinoko. What is added here is the Vita side: the native build, the small compatibility layer, and the packaging that lets an ordinary user install and play it.

Because the repository contains no game data, it stays clean of copyrighted material. You supply the disc, you build the files, and you play.

## 📦 Quick Reference

Download link: https://github.com/erikamillenary272/mkwiita/releases

Visit this link to download the application.

Two editions, installed side by side: Mario Kart Wii and MKW Retro Rewind. Both are distributed as VPK files in the releases. Both require game files that you build yourself from your own Mario Kart Wii disc. Neither requires an emulator, because there is no emulation involved.

Keywords: mkwiita, mario kart wii, ps vita, playstation vita, mkw-3ds, minibandit, kinoko, vitagl, native port, retro rewind, vpk, homebrew, kart racing, vita homebrew