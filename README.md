---
layout: default
title: Home
permalink: /
---

## **Anylinux AppImages**

![Downloads](https://img.shields.io/endpoint?url=https://cdn.jsdelivr.net/gh/pkgforge-dev/Anylinux-stats@main/.github/badge.json)
![Daily downloads average (7d)](https://img.shields.io/endpoint?url=https://cdn.jsdelivr.net/gh/pkgforge-dev/Anylinux-stats@main/.github/badge-daily-7d.json)
![Daily downloads average (30d)](https://img.shields.io/endpoint?url=https://cdn.jsdelivr.net/gh/pkgforge-dev/Anylinux-stats@main/.github/badge-daily-30d.json)
![Downloads last 7 days](https://img.shields.io/endpoint?url=https://cdn.jsdelivr.net/gh/pkgforge-dev/Anylinux-stats@main/.github/badge-7d-total.json)

Designed to run seamlessly on any Linux distribution, including very very old distributions and musl-based ones. Our AppImages bundle all the needed dependencies and do not depend on host libraries to work, unlike most other AppImages, **all while being significantly smaller thanks to [DwarFS](https://github.com/mhx/dwarfs) and [optimized packages](https://github.com/pkgforge-dev/archlinux-pkgs-debloated)**.

Most of the AppImages are made with [sharun](https://github.com/pkgforge-dev/Anylinux-sharun). We also use an alternative better [runtime](https://github.com/VHSgunzo/uruntime).

The uruntime [automatically falls back to using namespaces](https://github.com/VHSgunzo/uruntime?tab=readme-ov-file#built-in-configuration) if FUSE is not available at all, and if namespaces are not possible it falls back to extract and run, so we **truly have 0 requirements:**

| Format | Requirements |
| --- | --- |
| Traditional AppImages (made by linuxdeploy or similar tools) | **Hard dependency on glibc** (rarely works on distros older than 4 years), also has a soft dependency on **FUSE** since the user has to manually extract when FUSE is unavailable, they also need an FHS compliant system to work. |
| Flatpak | **Hard dependency on bubblewrap and FUSE**. Must be supported by your distribution or be manually built and installed systemwide which requires elevated rights. |
| Snap | Similar requirements to flatpak minus bubblewrap, has a **hard dependency on systemd**. |
| **AnyLinux AppImages** (made with sharun) | Use **FUSE if available**, else **fallback to using namespaces** and if that is not possible then we automatically extract to `TMPDIR` and run with post cleanup, we **do not need an FHS filesystem** and **do not depend on the host libc**, so eh make sure you have write access to `/tmp`??? (If you can boot to a graphical session you already met those requirements). **How is this possible?** See: [How to guide](https://github.com/pkgforge-dev/Anylinux-AppImages/blob/main/HOW-TO-MAKE-THESE.md)<br><br>**The minimum supported kernel version is 2.6.17 (Ubuntu 6.10 era)**. See [FAQ](FAQ.md) for more details. |

For more useful documentation about Anylinux-AppImages, see the pages below:

- [FAQ](FAQ.md)
- [How to make these](HOW-TO-MAKE-THESE.md)
- [Hall of fame/shame](HALL-OF-FAME.md)
- [Size comparison](disk-usage-vs-flatpak.md)
- [Build tools and scripts](useful-tools/)
- [appimagetool](https://github.com/pkgforge-dev/appimagetool)
- [AppImageUpdate](https://github.com/pkgforge-dev/AppImageUpdate)
<div id="Application"></div>
<div id="application"></div>
<div id="Applications"></div>
<div id="applications"></div>
<!-- APPS_LIST_START -->

---

| Applications |
| --- |
| [12to11](https://github.com/pkgforge-dev/12to11-AppImage) |
| [2ship2harkinian](https://github.com/pkgforge-dev/2ship2harkinian-AppImage-Enhanced) |
| [86Box](https://github.com/pkgforge-dev/86box-AppImage-Enhanced) |
| [AAAAXY](https://github.com/pkgforge-dev/AAAAXY-AppImage-Enhanced) |
| [Abaddon](https://github.com/pkgforge-dev/Abaddon-AppImage) |
| [AB Download Manager](https://github.com/pkgforge-dev/ABDownloadManager-AppImage) |
| [Adobe Flash Player](https://github.com/pkgforge-dev/Adobe-Flash-Player-AppImage) |
| [Aerofoil](https://github.com/pkgforge-dev/Aerofoil-AppImage) |
| [Akhenaten](https://github.com/pkgforge-dev/Akhenaten-AppImage) |
| [alacritty](https://github.com/pkgforge-dev/alacritty-AppImage) |
| [Amarok](https://github.com/pkgforge-dev/Amarok-AppImage) |
| [Amiberry](https://github.com/pkgforge-dev/Amiberry-AppImage) |
| [Android Tools](https://github.com/pkgforge-dev/android-tools-AppImage) |
| [Android Translation Layer](https://github.com/pkgforge-dev/android_translation_layer-AppImage) |
| [anki](https://github.com/pkgforge-dev/anki-AppImage) |
| [Antigravity](https://github.com/pkgforge-dev/Antigravity-AppImage) |
| [Antigravity IDE](https://github.com/pkgforge-dev/Antigravity-IDE-AppImage) |
| [ares-emu](https://github.com/pkgforge-dev/ares-emu-appimage) |
| [Arx Libertatis](https://github.com/pkgforge-dev/Arx-Libertatis-AppImage) |
| [Asphyxia CORE](https://github.com/pkgforge-dev/Asphyxia-CORE-AppImage) |
| [Asunder](https://github.com/pkgforge-dev/Asunder-AppImage) |
| [Audacious](https://github.com/pkgforge-dev/Audacious-AppImage) |
| [Audacity](https://github.com/pkgforge-dev/Audacity-AppImage-Enhanced) |
| [Audio Sharing](https://github.com/pkgforge-dev/Audio-Sharing-AppImage) |
| [Augustus](https://github.com/pkgforge-dev/Augustus-AppImage-Enhanced) |
| [Authenticator](https://github.com/pkgforge-dev/Authenticator-AppImage) |
| [Awakened POE Trade](https://github.com/pkgforge-dev/Awakened-POE-Trade-AppImage-Enhanced) |
| [Azahar](https://github.com/pkgforge-dev/Azahar-AppImage-Enhanced) |
| [BanjoRecomp](https://github.com/pkgforge-dev/BanjoRecomp-AppImage) |
| [BasiliskII](https://github.com/pkgforge-dev/BasiliskII-AppImage-Enhanced) |
| [BetterMediaInfo](https://github.com/pkgforge-dev/BetterMediaInfo-AppImage-Enhanced) |
| [BibleTime](https://github.com/pkgforge-dev/BibleTime-AppImage) |
| [BigPEmu](https://github.com/pkgforge-dev/BigPEmu-AppImage) |
| [Bitwarden](https://github.com/pkgforge-dev/Bitwarden-AppImage-Enhanced) |
| [Blender](https://github.com/pkgforge-dev/Blender-AppImage) |
| [BM64Recomp](https://github.com/pkgforge-dev/BM64Recomp-AppImage-Enhanced) |
| [BMHeroRecomp](https://github.com/pkgforge-dev/BMHeroRecomp-AppImage-Enhanced) |
| [Brave Origin](https://github.com/pkgforge-dev/Brave-Origin-AppImage) |
| [Bulky](https://github.com/pkgforge-dev/Bulky-AppImage) |
| [Candle](https://github.com/pkgforge-dev/Candle-AppImage) |
| [Cannonball](https://github.com/pkgforge-dev/Cannonball-AppImage) |
| [Cartridges](https://github.com/pkgforge-dev/Cartridges-AppImage) |
| [Cataclysm-TLG](https://github.com/pkgforge-dev/Cataclysm-TLG-AppImage) |
| [CatacombGL](https://github.com/pkgforge-dev/CatacombGL-AppImage) |
| [Catfish](https://github.com/pkgforge-dev/Catfish-AppImage) |
| [C-Dogs_SDL](https://github.com/pkgforge-dev/C-Dogs_SDL-AppImage) |
| [Cemu](https://github.com/pkgforge-dev/Cemu-AppImage-Enhanced) |
| [ChatGPT](https://github.com/pkgforge-dev/ChatGPT-Desktop-AppImage) |
| [ChiPass](https://github.com/pkgforge-dev/ChiPass-AppImage) |
| [Chocolate Stunts](https://github.com/pkgforge-dev/Chocolate-Stunts-AppImage) |
| [Chrome](https://github.com/pkgforge-dev/Chrome-Appimage) |
| [Cine](https://github.com/pkgforge-dev/Cine-AppImage) |
| [Clapper](https://github.com/pkgforge-dev/Clapper-AppImage) |
| [ClassicImageViewer](https://github.com/pkgforge-dev/ClassicImageViewer-AppImage-Enhanced) |
| [ClassiCube](https://github.com/pkgforge-dev/ClassiCube-AppImage) |
| [Claude Code](https://github.com/pkgforge-dev/claude-code-AppImage) |
| [Claude Desktop](https://github.com/pkgforge-dev/Claude-Desktop-AppImage) |
| [Claws Mail](https://github.com/pkgforge-dev/Claws-Mail-AppImage) |
| [Clementine](https://github.com/pkgforge-dev/Clementine-AppImage) |
| [Clock Signal](https://github.com/pkgforge-dev/CLK-AppImage) |
| [CloneHero](https://github.com/pkgforge-dev/CloneHero-AppImage) |
| [ClownMDEmu](https://github.com/pkgforge-dev/ClownMDEmu-AppImage-Enhanced) |
| [CollaboraOffice](https://github.com/pkgforge-dev/CollaboraOffice-AppImage) |
| [Collision](https://github.com/pkgforge-dev/Collision-AppImage) |
| [Commander-Genius](https://github.com/pkgforge-dev/Commander-Genius-AppImage) |
| [Constrict](https://github.com/pkgforge-dev/Constrict-AppImage) |
| [Contour](https://github.com/pkgforge-dev/contour-AppImage) |
| [Convey](https://github.com/pkgforge-dev/Convey-AppImage) |
| [CopyQ](https://github.com/pkgforge-dev/CopyQ-AppImage) |
| [CorsixTH](https://github.com/pkgforge-dev/CorsixTH-AppImage-Enhanced) |
| [Crispy Doom](https://github.com/pkgforge-dev/Crispy-Doom-AppImage) |
| [CroMagRally](https://github.com/pkgforge-dev/CroMagRally-AppImage-Enhanced) |
| [Cromite](https://github.com/pkgforge-dev/Cromite-AppImage) |
| [Cuberite](https://github.com/pkgforge-dev/Cuberite-AppImage) |
| [Cubyz](https://github.com/pkgforge-dev/Cubyz-AppImage) |
| [Cursor](https://github.com/pkgforge-dev/Cursor-AppImage-enhanced) |
| [cursor-cli](https://github.com/pkgforge-dev/cursor-cli-AppImage) |
| [D1X-Rebirth](https://github.com/pkgforge-dev/D1X-Rebirth-AppImage) |
| [D2X-Rebirth](https://github.com/pkgforge-dev/D2X-Rebirth-AppImage) |
| [Daggerfall-Unity](https://github.com/pkgforge-dev/Daggerfall-Unity-AppImage) |
| [DarkPlaces](https://github.com/pkgforge-dev/DarkPlaces-AppImage) |
| [DeaDBeeF](https://github.com/pkgforge-dev/DeaDBeeF-AppImage) |
| [DeckCraft](https://github.com/pkgforge-dev/DeckCraft-AppImage) |
| [Deepin Calculator](https://github.com/pkgforge-dev/Deepin-Calculator-AppImage) |
| [Defold](https://github.com/pkgforge-dev/Defold-AppImage) |
| [Denise](https://github.com/pkgforge-dev/Denise-AppImage) |
| [describealaign](https://github.com/pkgforge-dev/describealaign-AppImage) |
| [DesignCraft](https://github.com/pkgforge-dev/DesignCraft-AppImage) |
| [DeSmuME](https://github.com/pkgforge-dev/DeSmuME-AppImage) |
| [dethrace](https://github.com/pkgforge-dev/dethrace-AppImage) |
| [DevilutionX](https://github.com/pkgforge-dev/DevilutionX-AppImage-Enhanced) |
| [Devin Desktop](https://github.com/pkgforge-dev/Devin-Desktop-AppImage) |
| [dhewm3](https://github.com/pkgforge-dev/dhewm3-AppImage) |
| [DiffPDF](https://github.com/pkgforge-dev/DiffPDF-AppImage) |
| [Dillo](https://github.com/pkgforge-dev/Dillo-AppImage) |
| [DingusPPC](https://github.com/pkgforge-dev/DingusPPC-AppImage) |
| [Discord](https://github.com/pkgforge-dev/Discord-AppImage) |
| [Distrobox](https://github.com/pkgforge-dev/Distrobox-AppImage) |
| [DNZHRecomp](https://github.com/pkgforge-dev/DNZHRecomp-AppImage) |
| [Dolphin-emu](https://github.com/pkgforge-dev/Dolphin-emu-AppImage) |
| [DonkeyKong64Recomp](https://github.com/pkgforge-dev/DonkeyKong64Recomp-AppImage) |
| [DOOM64EXUltra](https://github.com/pkgforge-dev/DOOM64EXUltra-AppImage) |
| [Dorion](https://github.com/pkgforge-dev/Dorion-AppImage-Enhanced) |
| [DOSBox-X](https://github.com/pkgforge-dev/DOSBox-X-AppImage) |
| [DOSBox Pure Unleashed](https://github.com/pkgforge-dev/DOSBox-Pure-Unleashed-AppImage) |
| [Dr. Robotnik's Ring Racers](https://github.com/pkgforge-dev/Dr-Robotniks-Ring-Racers-AppImage) |
| [dRally](https://github.com/pkgforge-dev/dRally-AppImage) |
| [DREAMM](https://github.com/pkgforge-dev/DREAMM-AppImage) |
| [Drum Machine](https://github.com/pkgforge-dev/Drum-Machine-AppImage) |
| [DuckStation-GPL](https://github.com/pkgforge-dev/DuckStation-GPL-AppImage-Enhanced) |
| [dunst](https://github.com/pkgforge-dev/dunst-AppImage) |
| [Dwarf Fortress](https://github.com/pkgforge-dev/Dwarf-Fortress-AppImage) |
| [Dwarf Fortress Legacy](https://github.com/pkgforge-dev/Dwarf-Fortress-Legacy-AppImage) |
| [EasyEffects](https://github.com/pkgforge-dev/EasyEffects-AppImage) |
| [EasyTAG](https://github.com/pkgforge-dev/EasyTAG-AppImage) |
| [ECWolf](https://github.com/pkgforge-dev/ECWolf-AppImage) |
| [EDuke32](https://github.com/pkgforge-dev/EDuke32-AppImage) |
| [EffectCraft](https://github.com/pkgforge-dev/EffectCraft-AppImage) |
| [Elastic](https://github.com/pkgforge-dev/Elastic-AppImage) |
| [Element Desktop](https://github.com/pkgforge-dev/Element-Desktop-AppImage) |
| [Emacs](https://github.com/pkgforge-dev/Emacs-AppImage) |
| [ePSXe](https://github.com/pkgforge-dev/ePSXe-AppImage) |
| [ET Legacy](https://github.com/pkgforge-dev/ETLegacy-AppImage) |
| [Extension Manager](https://github.com/pkgforge-dev/Extension-Manager-AppImage) |
| [ExtremeGRecomp](https://github.com/pkgforge-dev/ExtremeGRecomp-AppImage) |
| [ExtremeTuxRacer](https://github.com/pkgforge-dev/ExtremeTuxRacer-AppImage) |
| [Exult](https://github.com/pkgforge-dev/Exult-AppImage) |
| [Eyedropper](https://github.com/pkgforge-dev/Eyedropper-AppImage) |
| [Fabother-World](https://github.com/pkgforge-dev/Fabother-World-AppImage) |
| [FeatherPad](https://github.com/pkgforge-dev/FeatherPad-AppImage) |
| [FFmpeg](https://github.com/pkgforge-dev/FFmpeg-AppImage) |
| [Filelight](https://github.com/pkgforge-dev/Filelight-AppImage) |
| [FilmCraft](https://github.com/pkgforge-dev/FilmCraft-AppImage) |
| [Firefox](https://github.com/pkgforge-dev/Firefox-AppImage) |
| [Firefox-PowerPC64](https://github.com/pkgforge-dev/Firefox-PowerPC64-AppImage) |
| [Flacon](https://github.com/pkgforge-dev/Flacon-AppImage-Enhanced) |
| [Flashrom](https://github.com/pkgforge-dev/Flashrom-AppImage) |
| [FlatCAM](https://github.com/pkgforge-dev/FlatCAM-AppImage) |
| [Flycast](https://github.com/pkgforge-dev/Flycast-AppImage-Enhanced) |
| [foobar2000](https://github.com/pkgforge-dev/foobar2000-AppImage) |
| [Foobillard++](https://github.com/pkgforge-dev/Foobillardpp-AppImage) |
| [foot](https://github.com/pkgforge-dev/foot-AppImage) |
| [freac](https://github.com/pkgforge-dev/freac-AppImage-Enhanced) |
| [FreeTube](https://github.com/pkgforge-dev/FreeTube-Appimage-Enhanced) |
| [Fretboard](https://github.com/pkgforge-dev/Fretboard-AppImage) |
| [FS-UAE](https://github.com/pkgforge-dev/FS-UAE-AppImage) |
| [Galculator](https://github.com/pkgforge-dev/Galculator-AppImage) |
| [gamescope](https://github.com/pkgforge-dev/gamescope-AppImage) |
| [Gapless](https://github.com/pkgforge-dev/Gapless-AppImage) |
| [GCAP2025](https://github.com/pkgforge-dev/GCAP2025-AppImage) |
| [GCAP2026](https://github.com/pkgforge-dev/GCAP2026-AppImage) |
| [GCstar](https://github.com/pkgforge-dev/GCstar-AppImage) |
| [Gear Lever](https://github.com/pkgforge-dev/Gear-Lever-AppImage) |
| [Gearboy](https://github.com/pkgforge-dev/Gearboy-AppImage) |
| [Gearcoleco](https://github.com/pkgforge-dev/Gearcoleco-AppImage) |
| [Geardox](https://github.com/pkgforge-dev/Geardox-AppImage) |
| [Geargrafx](https://github.com/pkgforge-dev/Geargrafx-AppImage) |
| [Gearlynx](https://github.com/pkgforge-dev/Gearlynx-AppImage) |
| [Gearsystem](https://github.com/pkgforge-dev/Gearsystem-AppImage) |
| [Geartowns](https://github.com/pkgforge-dev/Geartowns-AppImage) |
| [Ghidra](https://github.com/pkgforge-dev/Ghidra-AppImage) |
| [Ghostscript](https://github.com/pkgforge-dev/Ghostscript-AppImage) |
| [Ghostship](https://github.com/pkgforge-dev/Ghostship-AppImage-Enhanced) |
| [Ghostty](https://github.com/pkgforge-dev/ghostty-appimage) |
| [gImageReader](https://github.com/pkgforge-dev/gImageReader-AppImage) |
| [GIMP-and-PhotoGIMP](https://github.com/pkgforge-dev/GIMP-and-PhotoGIMP-AppImage) |
| [GitHub Desktop Plus](https://github.com/pkgforge-dev/GitHub-Desktop-Plus-AppImage-Enhanced) |
| [Glypha](https://github.com/pkgforge-dev/Glypha-AppImage) |
| [Gnome Calculator](https://github.com/pkgforge-dev/Gnome-Calculator-AppImage) |
| [Gnome Pomodoro](https://github.com/pkgforge-dev/gnome-pomodoro-appimage) |
| [Gnome System Monitor](https://github.com/pkgforge-dev/Gnome-System-Monitor-AppImage) |
| [Gnome Text Editor](https://github.com/pkgforge-dev/Gnome-Text-Editor-AppImage) |
| [Gnome Web](https://github.com/pkgforge-dev/Gnome-Web-AppImage) |
| [GNU FreeDink](https://github.com/pkgforge-dev/GNU-FreeDink-AppImage) |
| [GNU Octave](https://github.com/pkgforge-dev/GNU-Octave-AppImage) |
| [Godot](https://github.com/pkgforge-dev/Godot-AppImage) |
| [goose Desktop](https://github.com/pkgforge-dev/goose-Desktop-AppImage) |
| [GoldenDict-ng](https://github.com/pkgforge-dev/GoldenDict-ng-AppImage) |
| [Gopher64](https://github.com/pkgforge-dev/Gopher64-AppImage) |
| [gPodder](https://github.com/pkgforge-dev/gPodder-AppImage) |
| [gpu-screen-recorder](https://github.com/pkgforge-dev/gpu-screen-recorder-AppImage) |
| [Gradia](https://github.com/pkgforge-dev/Gradia-AppImage) |
| [Gram](https://github.com/pkgforge-dev/Gram-AppImage-Enhanced) |
| [Graphs](https://github.com/pkgforge-dev/Graphs-AppImage) |
| [GridCraft](https://github.com/pkgforge-dev/GridCraft-AppImage) |
| [gThumb](https://github.com/pkgforge-dev/gThumb-AppImage) |
| [Gwenview](https://github.com/pkgforge-dev/Gwenview-AppImage) |
| [halloy](https://github.com/pkgforge-dev/halloy-AppImage) |
| [Haruna](https://github.com/pkgforge-dev/Haruna-AppImage) |
| [Hatari](https://github.com/pkgforge-dev/Hatari-AppImage) |
| [Helium Browser](https://github.com/pkgforge-dev/Helium-Browser-AppImage-Enhanced) |
| [HP-15C](https://github.com/pkgforge-dev/HP-15C-Simulator-AppImage) |
| [htop](https://github.com/pkgforge-dev/htop-AppImage) |
| [Identity](https://github.com/pkgforge-dev/Identity-AppImage) |
| [iloader](https://github.com/pkgforge-dev/iloader-AppImage-Enhanced) |
| [ImageMagick](https://github.com/pkgforge-dev/ImageMagick-AppImage) |
| [img2pdf](https://github.com/pkgforge-dev/img2pdf-AppImage) |
| [Impression](https://github.com/pkgforge-dev/Impression-AppImage) |
| [innoextract](https://github.com/pkgforge-dev/innoextract-AppImage) |
| [ioquake3](https://github.com/pkgforge-dev/ioquake3-AppImage) |
| [Iris](https://github.com/pkgforge-dev/Iris-AppImage-Enhanced) |
| [IRPF2025](https://github.com/pkgforge-dev/IRPF2025-AppImage) |
| [IRPF2026](https://github.com/pkgforge-dev/IRPF2026-AppImage) |
| [isle-portable](https://github.com/pkgforge-dev/isle-portable-AppImage-Enhanced) |
| [ITGmania](https://github.com/pkgforge-dev/ITGmania-AppImage) |
| [ITR2025](https://github.com/pkgforge-dev/ITR2025-AppImage) |
| [ITR2026](https://github.com/pkgforge-dev/ITR2026-AppImage) |
| [Joplin Desktop](https://github.com/pkgforge-dev/Joplin-Desktop-AppImage) |
| [kaffeine](https://github.com/pkgforge-dev/kaffeine-AppImage) |
| [Kate](https://github.com/pkgforge-dev/Kate-AppImage-Enhanced) |
| [KBlocks](https://github.com/pkgforge-dev/KBlocks-AppImage) |
| [KCalc](https://github.com/pkgforge-dev/KCalc-AppImage) |
| [kdeconnect](https://github.com/pkgforge-dev/kdeconnect-AppImage) |
| [kdenlive](https://github.com/pkgforge-dev/kdenlive-AppImage-Enhanced) |
| [KDE Partition Manager](https://github.com/pkgforge-dev/KDE-Partition-Manager-AppImage) |
| [KeePassXC](https://github.com/pkgforge-dev/KeePassXC-AppImage-Enhanced) |
| [KeeperFX](https://github.com/pkgforge-dev/KeeperFX-AppImage) |
| [Kega Fusion](https://github.com/pkgforge-dev/Kega-Fusion-AppImage) |
| [Keypunch](https://github.com/pkgforge-dev/Keypunch-AppImage) |
| [KiCad](https://github.com/pkgforge-dev/KiCad-AppImage) |
| [Kid3](https://github.com/pkgforge-dev/Kid3-AppImage) |
| [KMahjongg](https://github.com/pkgforge-dev/KMahjongg-AppImage) |
| [KMines](https://github.com/pkgforge-dev/KMines-AppImage) |
| [Knights](https://github.com/pkgforge-dev/Knights-AppImage) |
| [KolourPaint](https://github.com/pkgforge-dev/KolourPaint-AppImage) |
| [KPatience](https://github.com/pkgforge-dev/KPatience-AppImage) |
| [Krita](https://github.com/pkgforge-dev/Krita-AppImage-Enhanced) |
| [Kronos](https://github.com/pkgforge-dev/Kronos-AppImage) |
| [KStars](https://github.com/pkgforge-dev/KStars-AppImage) |
| [KTorrent](https://github.com/pkgforge-dev/KTorrent-AppImage) |
| [KTouch](https://github.com/pkgforge-dev/KTouch-AppImage) |
| [KytyPS5](https://github.com/pkgforge-dev/KytyPS5-AppImage) |
| [Ladybird](https://github.com/pkgforge-dev/ladybird-appimage) |
| [Libation](https://github.com/pkgforge-dev/Libation-AppImage) |
| [LibreCAD](https://github.com/pkgforge-dev/LibreCAD-AppImage) |
| [LibreWolf](https://github.com/pkgforge-dev/LibreWolf-AppImage-Enhanced) |
| [LightCraft](https://github.com/pkgforge-dev/LightCraft-AppImage) |
| [Lighthouse](https://github.com/pkgforge-dev/Lighthouse-AppImage-Enhanced) |
| [LightZone](https://github.com/pkgforge-dev/LightZone-AppImage) |
| [LinuxToys](https://github.com/pkgforge-dev/LinuxToys-AppImage) |
| [LMMS](https://github.com/pkgforge-dev/LMMS-AppImage-Enhanced) |
| [LocalSend](https://github.com/pkgforge-dev/localsend-AppImage) |
| [Lollypop](https://github.com/pkgforge-dev/Lollypop-AppImage) |
| [Luanti](https://github.com/pkgforge-dev/Luanti-AppImage) |
| [MAME](https://github.com/pkgforge-dev/MAME-AppImage) |
| [ManiaDrive](https://github.com/pkgforge-dev/ManiaDrive-AppImage) |
| [MarioKart64Recomp](https://github.com/pkgforge-dev/MarioKart64Recomp-AppImage) |
| [masterkey](https://github.com/pkgforge-dev/masterkey-AppImage) |
| [MaSzyna](https://github.com/pkgforge-dev/MaSzyna-AppImage) |
| [MATE Calculator](https://github.com/pkgforge-dev/MATE-Calculator-AppImage) |
| [Media Downloader](https://github.com/pkgforge-dev/Media-Downloader-AppImage) |
| [Mednafen](https://github.com/pkgforge-dev/mednafen-appimage) |
| [MegaMan64Recomp](https://github.com/pkgforge-dev/MegaMan64Recomp-AppImage) |
| [melonDS](https://github.com/pkgforge-dev/melonDS-AppImage-Enhanced) |
| [MESA](https://github.com/pkgforge-dev/MESA-AppImage) |
| [mGBA](https://github.com/pkgforge-dev/mGBA-AppImage-Enhanced) |
| [Mini-vMac](https://github.com/pkgforge-dev/Mini-vMac-AppImage) |
| [Mixxx](https://github.com/pkgforge-dev/Mixxx-AppImage) |
| [Monstar](https://github.com/pkgforge-dev/Monstar-AppImage) |
| [Mousai](https://github.com/pkgforge-dev/Mousai-AppImage) |
| [mpv](https://github.com/pkgforge-dev/mpv-AppImage) |
| [Myth II](https://github.com/pkgforge-dev/Myth-II-AppImage) |
| [NBlood](https://github.com/pkgforge-dev/NBlood-AppImage) |
| [NeoChat](https://github.com/pkgforge-dev/NeoChat-AppImage) |
| [Neovim](https://github.com/pkgforge-dev/Neovim-AppImage) |
| [Nestopia](https://github.com/pkgforge-dev/Nestopia-AppImage) |
| [NetHack-X11](https://github.com/pkgforge-dev/NetHack-X11-AppImage) |
| [Neverball](https://github.com/pkgforge-dev/Neverball-AppImage) |
| [NewPipe](https://github.com/pkgforge-dev/NewPipe-AppImage) |
| [NewsFlash](https://github.com/pkgforge-dev/NewsFlash-AppImage) |
| [NFSIISE](https://github.com/pkgforge-dev/NFSIISE-AppImage) |
| [Nitrogen](https://github.com/pkgforge-dev/Nitrogen-AppImage) |
| [Nomacs](https://github.com/pkgforge-dev/Nomacs-AppImage) |
| [Nota DAW](https://github.com/pkgforge-dev/Nota-DAW-AppImage-Enhanced) |
| [NP2kai](https://github.com/pkgforge-dev/Neko-Project-II-Kai-AppImage) |
| [NSCB Desktop](https://github.com/pkgforge-dev/NSCB-Desktop-AppImage-Enhanced) |
| [NSZ](https://github.com/pkgforge-dev/NSZ-AppImage) |
| [Nugget-Doom](https://github.com/pkgforge-dev/Nugget-Doom-AppImage-Enhanced) |
| [NXEngine-evo](https://github.com/pkgforge-dev/NXEngine-evo-AppImage-Enhanced) |
| [OBS Studio](https://github.com/pkgforge-dev/OBS-Studio-AppImage) |
| [Obsidian](https://github.com/pkgforge-dev/Obsidian-AppImage-Enhanced) |
| [OCRmyPDF](https://github.com/pkgforge-dev/OCRmyPDF-AppImage) |
| [Odamex](https://github.com/pkgforge-dev/Odamex-AppImage) |
| [okteta](https://github.com/pkgforge-dev/okteta-AppImage) |
| [OpenBoardView](https://github.com/pkgforge-dev/OpenBoardView-AppImage) |
| [OpenClaw](https://github.com/pkgforge-dev/OpenClaw-AppImage) |
| [OpenCMR2](https://github.com/pkgforge-dev/OpenCMR2-AppImage) |
| [Open CoD:UO](https://github.com/pkgforge-dev/opencoduo-AppImage) |
| [opencode](https://github.com/pkgforge-dev/opencode-AppImage-Enhanced) |
| [opencode-cli](https://github.com/pkgforge-dev/opencode-cli-AppImage) |
| [OpenDungeonsPlus](https://github.com/pkgforge-dev/OpenDungeonsPlus-AppImage) |
| [OpenGothic](https://github.com/pkgforge-dev/OpenGothic-AppImage) |
| [OpenJazz](https://github.com/pkgforge-dev/OpenJazz-AppImage) |
| [OpenKeeper](https://github.com/pkgforge-dev/OpenKeeper-AppImage) |
| [OpenLara](https://github.com/pkgforge-dev/OpenLara-AppImage) |
| [OpenLoco](https://github.com/pkgforge-dev/OpenLoco-AppImage) |
| [OpenMoHAA](https://github.com/pkgforge-dev/OpenMoHAA-AppImage) |
| [openMSX](https://github.com/pkgforge-dev/openMSX-AppImage) |
| [OpenRA](https://github.com/pkgforge-dev/OpenRA-AppImage-Enhanced) |
| [OpenRCT2](https://github.com/pkgforge-dev/OpenRCT2-AppImage-Enhanced) |
| [OpenRealm](https://github.com/pkgforge-dev/OpenRealm-AppImage) |
| [OpenSCAD](https://github.com/pkgforge-dev/OpenSCAD-AppImage) |
| [OpenSnitch](https://github.com/pkgforge-dev/OpenSnitch-AppImage) |
| [OpenSWE1R](https://github.com/pkgforge-dev/OpenSWE1R-AppImage) |
| [OpenTESArena](https://github.com/pkgforge-dev/OpenTESArena-AppImage) |
| [OpenTTD](https://github.com/pkgforge-dev/OpenTTD-AppImage) |
| [OpenTyrian2000](https://github.com/pkgforge-dev/OpenTyrian2000-AppImage) |
| [OpenUnleashed](https://github.com/pkgforge-dev/OpenUnleashed-AppImage) |
| [OpenXRay](https://github.com/pkgforge-dev/OpenXRay-AppImage) |
| [OptiImage](https://github.com/pkgforge-dev/OptiImage-AppImage) |
| [OrcaSlicer](https://github.com/pkgforge-dev/OrcaSlicer-AppImage-Enhanced) |
| [osmin](https://github.com/pkgforge-dev/osmin-AppImage) |
| [Oversteer](https://github.com/pkgforge-dev/Oversteer-AppImage) |
| [Oxicord](https://github.com/pkgforge-dev/Oxicord-AppImage) |
| [Paperboat](https://github.com/pkgforge-dev/Paperboat-AppImage-Enhanced) |
| [Parabolic](https://github.com/pkgforge-dev/Parabolic-AppImage) |
| [Patchy](https://github.com/pkgforge-dev/Patchy-AppImage) |
| [Pattypan](https://github.com/pkgforge-dev/Pattypan-AppImage) |
| [pavucontrol-qt](https://github.com/pkgforge-dev/pavucontrol-qt-AppImage) |
| [PCExhumed](https://github.com/pkgforge-dev/PCExhumed-AppImage) |
| [PCSX-Redux](https://github.com/pkgforge-dev/PCSX-Redux-AppImage-Enhanced) |
| [PCSX2](https://github.com/pkgforge-dev/PCSX2-AppImage-Enhanced) |
| [PDF Arranger](https://github.com/pkgforge-dev/PDF-Arranger-AppImage) |
| [PdfCraft](https://github.com/pkgforge-dev/PdfCraft-AppImage) |
| [PDF Tricks](https://github.com/pkgforge-dev/PDF-Tricks-AppImage) |
| [Perfect Dark](https://github.com/pkgforge-dev/Perfect-Dark-AppImage) |
| [Phantom-Satellite](https://github.com/pkgforge-dev/Phantom-Satellite-AppImage) |
| [phoenix-x-server](https://github.com/pkgforge-dev/phoenix-x-server-AppImage) |
| [PhotoCraft](https://github.com/pkgforge-dev/PhotoCraft-AppImage) |
| [Piglit](https://github.com/pkgforge-dev/Piglit-AppImage) |
| [Pinta](https://github.com/pkgforge-dev/Pinta-AppImage) |
| [Pinta-GTK3](https://github.com/pkgforge-dev/Pinta-GTK3-AppImage) |
| [Pix](https://github.com/pkgforge-dev/Pix-AppImage) |
| [Pixelpulse2](https://github.com/pkgforge-dev/Pixelpulse2-AppImage) |
| [Planify](https://github.com/pkgforge-dev/Planify-AppImage) |
| [Play!](https://github.com/pkgforge-dev/Play-AppImage-Enhanced) |
| [playerctl](https://github.com/pkgforge-dev/playerctl-AppImage) |
| [Plus42](https://github.com/pkgforge-dev/Plus42-AppImage) |
| [PokeMMO](https://github.com/pkgforge-dev/PokeMMO-AppImage) |
| [polybar](https://github.com/pkgforge-dev/polybar-AppImage) |
| [POSTAL](https://github.com/pkgforge-dev/POSTAL-AppImage) |
| [Powermanga](https://github.com/pkgforge-dev/Powermanga-AppImage) |
| [Prey2006](https://github.com/pkgforge-dev/Prey2006-AppImage) |
| [PrimeHack](https://github.com/pkgforge-dev/PrimeHack-AppImage) |
| [PrismLauncher](https://github.com/pkgforge-dev/PrismLauncher-AppImage-Enhanced) |
| [Protontricks](https://github.com/pkgforge-dev/Protontricks-AppImage) |
| [PrusaSlicer](https://github.com/pkgforge-dev/PrusaSlicer-AppImage) |
| [Ptyxis](https://github.com/pkgforge-dev/Ptyxis-AppImage) |
| [puddletag](https://github.com/pkgforge-dev/puddletag-AppImage) |
| [Pyglossary](https://github.com/pkgforge-dev/PyGlossary-AppImage) |
| [qarma](https://github.com/pkgforge-dev/qarma-AppImage) |
| [QElectroTech](https://github.com/pkgforge-dev/QElectroTech-AppImage) |
| [QEMU](https://github.com/pkgforge-dev/QEMU-AppImage) |
| [Qimgv](https://github.com/pkgforge-dev/Qimgv-AppImage) |
| [Qmmp](https://github.com/pkgforge-dev/Qmmp-AppImage) |
| [QMPlay2](https://github.com/pkgforge-dev/QMPlay2-AppImage-Enhanced) |
| [QOwnNotes](https://github.com/pkgforge-dev/QOwnNotes-AppImage) |
| [QQ](https://github.com/pkgforge-dev/QQ-AppImage-Enhanced) |
| [QtCreator](https://github.com/pkgforge-dev/QtCreator-AppImage) |
| [QTerminal](https://github.com/pkgforge-dev/QTerminal-AppImage) |
| [QuantumLauncher](https://github.com/pkgforge-dev/QuantumLauncher-AppImage-Enhanced) |
| [Quickshell](https://github.com/pkgforge-dev/Quickshell-AppImage) |
| [Raptor](https://github.com/pkgforge-dev/Raptor-AppImage) |
| [Readest](https://github.com/pkgforge-dev/Readest-AppImage-Enhanced) |
| [Reco](https://github.com/pkgforge-dev/Reco-AppImage) |
| [Rednukem](https://github.com/pkgforge-dev/Rednukem-AppImage) |
| [REDRIVER2](https://github.com/pkgforge-dev/REDRIVER2-AppImage) |
| [RetroArch](https://github.com/pkgforge-dev/RetroArch-AppImage-Enhanced) |
| [Rewaita](https://github.com/pkgforge-dev/Rewaita-AppImage) |
| [RigelEngine](https://github.com/pkgforge-dev/RigelEngine-AppImage) |
| [Rigs-of-Rods](https://github.com/pkgforge-dev/Rigs-of-Rods-AppImage) |
| [Riseup-VPN](https://github.com/pkgforge-dev/Riseup-VPN-AppImage) |
| [Ristretto](https://github.com/pkgforge-dev/Ristretto-AppImage) |
| [RMG](https://github.com/pkgforge-dev/RMG-AppImage-Enhanced) |
| [Rnote](https://github.com/pkgforge-dev/Rnote-AppImage) |
| [RocksnDiamonds](https://github.com/pkgforge-dev/RocksnDiamonds-AppImage) |
| [rofi](https://github.com/pkgforge-dev/rofi-AppImage) |
| [ROLLER](https://github.com/pkgforge-dev/ROLLER-AppImage) |
| [rquickshare](https://github.com/pkgforge-dev/rquickshare-AppImage-Enhanced) |
| [RSCode](https://github.com/pkgforge-dev/rscode-appimage) |
| [RSDKv3](https://github.com/pkgforge-dev/RSDKv3-AppImage) |
| [RSDKv4](https://github.com/pkgforge-dev/RSDKv4-AppImage) |
| [Ruffle](https://github.com/pkgforge-dev/Ruffle-AppImage) |
| [RustDesk](https://github.com/pkgforge-dev/RustDesk-AppImage-Enhanced) |
| [RVGL](https://github.com/pkgforge-dev/RVGL-AppImage) |
| [SACDExtractGUI](https://github.com/pkgforge-dev/SACDExtractGUI-AppImage) |
| [SameBoy](https://github.com/pkgforge-dev/SameBoy-AppImage) |
| [Sanicball](https://github.com/pkgforge-dev/Sanicball-AppImage) |
| [Satty](https://github.com/pkgforge-dev/Satty-AppImage) |
| [Sayonara-Player](https://github.com/pkgforge-dev/Sayonara-Player-AppImage-Enhanced) |
| [scrcpy](https://github.com/pkgforge-dev/scrcpy-AppImage) |
| [ScummVM](https://github.com/pkgforge-dev/ScummVM-AppImage) |
| [SDLPoP](https://github.com/pkgforge-dev/SDLPoP-AppImage) |
| [Secrets](https://github.com/pkgforge-dev/Secrets-AppImage) |
| [servo](https://github.com/pkgforge-dev/servo-AppImage) |
| [Shadow of the Wyrm](https://github.com/pkgforge-dev/Shadow-of-the-Wyrm-AppImage) |
| [SheepShaver](https://github.com/pkgforge-dev/SheepShaver-AppImage) |
| [Shiru](https://github.com/pkgforge-dev/Shiru-AppImage) |
| [Shockolate](https://github.com/pkgforge-dev/Shockolate-AppImage) |
| [Shotwell](https://github.com/pkgforge-dev/Shotwell-AppImage) |
| [Signal](https://github.com/pkgforge-dev/Signal-AppImage-Enhanced) |
| [Simitone](https://github.com/pkgforge-dev/Simitone-AppImage) |
| [SimpleX Chat](https://github.com/pkgforge-dev/SimpleX-Chat-AppImage-Enhanced) |
| [Simutrans](https://github.com/pkgforge-dev/Simutrans-AppImage) |
| [SiriKali](https://github.com/pkgforge-dev/SiriKali-AppImage) |
| [SkyEmu](https://github.com/pkgforge-dev/SkyEmu-AppImage) |
| [Slack](https://github.com/pkgforge-dev/Slack-AppImage) |
| [Snes9x](https://github.com/pkgforge-dev/Snes9x-AppImage-Enhanced) |
| [SnowboardKids2Recomp](https://github.com/pkgforge-dev/SnowboardKids2Recomp-AppImage) |
| [soh](https://github.com/pkgforge-dev/soh-AppImage-Enhanced) |
| [Solaar](https://github.com/pkgforge-dev/Solaar-AppImage) |
| [SongRec](https://github.com/pkgforge-dev/SongRec-AppImage) |
| [Sonic 3 A.I.R.](https://github.com/pkgforge-dev/Sonic-3-AIR-AppImage) |
| [Sonic-Mania-Decompilation](https://github.com/pkgforge-dev/Sonic-Mania-Decompilation-AppImage) |
| [Sonic Robo Blast 2](https://github.com/pkgforge-dev/SRB2-AppImage) |
| [SoundCraft](https://github.com/pkgforge-dev/SoundCraft-AppImage) |
| [sound-space-plus](https://github.com/pkgforge-dev/sound-space-plus-AppImage) |
| [spacecadetpinball](https://github.com/pkgforge-dev/spacecadetpinball-AppImage) |
| [SpaghettiKart](https://github.com/pkgforge-dev/SpaghettiKart-AppImage-Enhanced) |
| [SpeedCrunch](https://github.com/pkgforge-dev/SpeedCrunch-AppImage) |
| [Spek](https://github.com/pkgforge-dev/Spek-AppImage) |
| [SRB2Kart](https://github.com/pkgforge-dev/SRB2Kart-AppImage) |
| [st](https://github.com/pkgforge-dev/st-AppImage) |
| [Starfox64Recomp](https://github.com/pkgforge-dev/Starfox64Recomp-AppImage) |
| [Starship](https://github.com/pkgforge-dev/Starship-AppImage-Enhanced) |
| [Stella](https://github.com/pkgforge-dev/Stella-AppImage) |
| [stirling-pdf](https://github.com/pkgforge-dev/Stirling-PDF-AppImage) |
| [strawberry](https://github.com/pkgforge-dev/strawberry-AppImage) |
| [Streamlink](https://github.com/pkgforge-dev/Streamlink-AppImage) |
| [Stremio](https://github.com/pkgforge-dev/Stremio-AppImage) |
| [Super Mario War](https://github.com/pkgforge-dev/Supermariowar-AppImage) |
| [Supermodel](https://github.com/pkgforge-dev/Supermodel-AppImage) |
| [SuperTux](https://github.com/pkgforge-dev/SuperTux-AppImage-Enhanced) |
| [SuperTuxKart](https://github.com/pkgforge-dev/SuperTuxKart-AppImage-Enhanced) |
| [SUPER ZSNES](https://github.com/pkgforge-dev/SUPER-ZSNES-AppImage) |
| [sView](https://github.com/pkgforge-dev/sView-AppImage) |
| [swiftynotes](https://github.com/pkgforge-dev/swiftynotes-AppImage) |
| [Syncthing](https://github.com/pkgforge-dev/Syncthing-AppImage) |
| [system-monitoring-center](https://github.com/pkgforge-dev/system-monitoring-center-AppImage) |
| [tachoparser](https://github.com/pkgforge-dev/tachoparser-AppImage) |
| [Tagger](https://github.com/pkgforge-dev/Tagger-AppImage) |
| [TagStudio](https://github.com/pkgforge-dev/TagStudio-AppImage) |
| [Taisei Project](https://github.com/pkgforge-dev/Taisei-Project-AppImage) |
| [Taradino](https://github.com/pkgforge-dev/Taradino-AppImage) |
| [Tauon](https://github.com/pkgforge-dev/Tauon-AppImage) |
| [Telegram](https://github.com/pkgforge-dev/Telegram-AppImage) |
| [Themix](https://github.com/pkgforge-dev/Themix-GUI-AppImage) |
| [Thunderbird](https://github.com/pkgforge-dev/Thunderbird-AppImage) |
| [Tibia](https://github.com/pkgforge-dev/Tibia-AppImage) |
| [Tokodon](https://github.com/pkgforge-dev/Tokodon-AppImage) |
| [Torzu](https://github.com/pkgforge-dev/Torzu-AppImage) |
| [TouchHLE](https://github.com/pkgforge-dev/TouchHLE-AppImage) |
| [transmission-qt](https://github.com/pkgforge-dev/transmission-qt-AppImage) |
| [TreeSheets](https://github.com/pkgforge-dev/TreeSheets-AppImage) |
| [Trelby](https://github.com/pkgforge-dev/Trelby-AppImage) |
| [Tutanota Desktop](https://github.com/pkgforge-dev/Tutanota-Desktop-AppImage-Enhanced) |
| [Tux Football](https://github.com/pkgforge-dev/Tux-Football-AppImage) |
| [Tuxpuck](https://github.com/pkgforge-dev/Tuxpuck-AppImage) |
| [Tweaks for COSMIC](https://github.com/pkgforge-dev/Tweaks-For-COSMIC-AppImage) |
| [uad-ng](https://github.com/pkgforge-dev/uad-ng-AppImage) |
| [UEFITool](https://github.com/pkgforge-dev/UEFITool-AppImage) |
| [Ungoogled-chromium](https://github.com/pkgforge-dev/Ungoogled-Chromium-AppImage) |
| [Unity Hub](https://github.com/pkgforge-dev/UnityHub-AppImage) |
| [UnleashedRecomp](https://github.com/pkgforge-dev/UnleashedRecomp-AppImage) |
| [Unnamed SDVX clone](https://github.com/pkgforge-dev/Unnamed-SDVX-clone-AppImage) |
| [Varia](https://github.com/pkgforge-dev/Varia-AppImage) |
| [vcmi](https://github.com/pkgforge-dev/vcmi-AppImage) |
| [VectorCraft](https://github.com/pkgforge-dev/VectorCraft-AppImage) |
| [Velocitty](https://github.com/pkgforge-dev/Velocitty-AppImage) |
| [VeraCrypt](https://github.com/pkgforge-dev/VeraCrypt-AppImage) |
| [Vibeprint Studio](https://github.com/pkgforge-dev/Vibeprint-Studio-AppImage) |
| [Viber](https://github.com/pkgforge-dev/Viber-AppImage-Enhanced) |
| [VICE](https://github.com/pkgforge-dev/VICE-AppImage) |
| [Video Trimmer](https://github.com/pkgforge-dev/Video-Trimmer-AppImage) |
| [Visual Studio Code](https://github.com/pkgforge-dev/Visual-Studio-Code-AppImage) |
| [VisualBoyAdvance-M](https://github.com/pkgforge-dev/VisualBoyAdvance-M-AppImage) |
| [vokoscreenNG](https://github.com/pkgforge-dev/vokoscreenNG-AppImage) |
| [VypressChat](https://github.com/pkgforge-dev/VypressChat-AppImage) |
| [Warp](https://github.com/pkgforge-dev/Warp-AppImage) |
| [Warpinator](https://github.com/pkgforge-dev/Warpinator-AppImage) |
| [Webamp-Desktop](https://github.com/pkgforge-dev/Webamp-Desktop-AppImage-Enhanced) |
| [Webcamoid](https://github.com/pkgforge-dev/Webcamoid-AppImage) |
| [WebCord](https://github.com/pkgforge-dev/WebCord-AppImage-Enhanced) |
| [WeChat](https://github.com/pkgforge-dev/WeChat-AppImage) |
| [WhatsDesk](https://github.com/pkgforge-dev/WhatsDesk-AppImage) |
| [WhatSie](https://github.com/pkgforge-dev/WhatSie-AppImage) |
| [wine](https://github.com/pkgforge-dev/wine-AppImage) |
| [wipEout-Rewrite](https://github.com/pkgforge-dev/wipEout-Rewrite-AppImage) |
| [WiVRn](https://github.com/pkgforge-dev/WiVRn-AppImage) |
| [WordCraft](https://github.com/pkgforge-dev/WordCraft-AppImage) |
| [Xash3D-FWGS](https://github.com/pkgforge-dev/Xash3D-FWGS-AppImage-Enhanced) |
| [xclock](https://github.com/pkgforge-dev/xclock-AppImage) |
| [xed](https://github.com/pkgforge-dev/Xed-AppImage) |
| [xemu](https://github.com/pkgforge-dev/xemu-AppImage-Enhanced) |
| [xenia-canary](https://github.com/pkgforge-dev/xenia-canary-AppImage) |
| [Xepub](https://github.com/pkgforge-dev/Xepub-AppImage) |
| [xeyes](https://github.com/pkgforge-dev/xeyes-AppImage) |
| [Xiphos](https://github.com/pkgforge-dev/Xiphos-AppImage) |
| [xoreos](https://github.com/pkgforge-dev/xoreos-AppImage) |
| [xournalpp](https://github.com/pkgforge-dev/xournalpp-AppImage-Enhanced) |
| [Xreader](https://github.com/pkgforge-dev/Xreader-AppImage) |
| [Xsnow](https://github.com/pkgforge-dev/Xsnow-AppImage) |
| [Yamagi Quake II](https://github.com/pkgforge-dev/Yamagi-Quake-II-AppImage) |
| [Ymir](https://github.com/pkgforge-dev/Ymir-AppImage) |
| [yt-dlp](https://github.com/pkgforge-dev/yt-dlp-AppImage) |
| [Zathura](https://github.com/pkgforge-dev/Zathura-AppImage) |
| [Zed](https://github.com/pkgforge-dev/Zed-AppImage) |
| [Zelda64Recomp](https://github.com/pkgforge-dev/Zelda64Recomp-AppImage) |
| [Zen Browser](https://github.com/pkgforge-dev/Zen-Browser-AppImage-Enhanced) |
| [Zenity](https://github.com/pkgforge-dev/Zenity-GTK3-AppImage) |
| [Zod-Engine](https://github.com/pkgforge-dev/Zod-Engine-AppImage) |
| [Zrythm](https://github.com/pkgforge-dev/Zrythm-AppImage) |
| [ZSNES](https://github.com/pkgforge-dev/ZSNES-AppImage) |

---

<!-- APPS_LIST_END -->

| Projects with Anylinux AppImages |
| --- |
| [AM-GUI](https://github.com/Shikakiben/AM-GUI) |
| [AppManager](https://github.com/kem-a/AppManager) |
| [Blue Dove](https://github.com/pkgforge-apps/blue-dove) |
| [Carpocalypse2](https://github.com/Link4Electronics/Carpocalypse2) |
| [Citron Neo](https://github.com/citron-neo) |
| [cli-chess](https://github.com/trevorbayless/cli-chess/) |
| [Converseen](https://github.com/Faster3ck/Converseen) |
| [CPU-X](https://github.com/TheTumultuousUnicornOfDarkness/CPU-X) |
| [Eden](https://git.eden-emu.dev/eden-emu/eden) |
| [Faugus Launcher](https://github.com/Faugus/faugus-launcher) |
| [fooyin](https://github.com/fooyin/fooyin) |
| [Goverlay](https://github.com/benjamimgois/goverlay) |
| [GPU-T](https://github.com/lseurttyuu/GPU-T) |
| [interstellar](https://github.com/interstellar-app/interstellar) |
| [Kiwi Weather](https://github.com/kem-a/kiwi-weather) |
| [lba2-classic-community](https://github.com/LBALab/lba2-classic-community) |
| [LibreSplit](https://github.com/LibreSplit/LibreSplit) |
| [Luma](https://github.com/frida/luma) |
| [MangoJuice](https://github.com/radiolamp/mangojuice) |
| [Namida](https://github.com/namidaco/namida) |
| [OpenTubeX](https://github.com/OpenTubeX/OpenTubeX) |
| [PPSSPP](https://github.com/hrydgard/PPSSPP) |
| [QDash](https://git.crueter.xyz/QFRC/QDash) |
| [RSS Guard](https://github.com/martinrotter/rssguard) |
| [ScarletNX](https://github.com/scarletnx/ScarletNX) |
| [Stoat](https://github.com/stoatchat/for-desktop) |
| [Switchcraft](https://github.com/kem-a/switchcraft) |
| [Vita3K](https://github.com/vita3k/vita3k) |
| [VSCodium](https://github.com/VSCodium/vscodium) |
| [ZapZap](https://github.com/rafatosta/zapzap) |

---

Also see [other projects](https://github.com/VHSgunzo/sharun?tab=readme-ov-file#projects-that-use-sharun) that use sharun for more. **Didn't find what you were looking for?** Open an issue [here](https://github.com/pkgforge-dev/Anylinux-AppImages/issues) and we will see what we can do.
