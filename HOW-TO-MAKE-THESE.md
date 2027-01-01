---
layout: default
title: How To Make These
---

# How to make truly portable AppImages that work on any linux system

-----------------------------------

## Index

-----------------------------------

- [Quick Start Guide](#quick-start-guide)
  - [Prerequisites](#prerequisites)
  - [Basic workflow](#basic-workflow)
  - [Step-by-step example](#step-by-step-example)
  - [Configurable environment variables](#configurable-environment-variables)
- [Understanding the approach](#understanding-the-approach)
  - [The problem](#the-problem)
  - [The solution](#the-solution)
  - [How does it work?](#how-does-it-work)
  - [Sharun](#sharun)
- [Further considerations](#further-considerations)
  - [Isn't this very bloated?](#isnt-this-very-bloated)
  - [What about nvidia?](#what-about-nvidia)
- [Examples and templates](#examples-and-templates)

-----------------------------------

## *Quick Start Guide*

**TL;DR:** Use [quick-sharun.sh](https://github.com/pkgforge-dev/Anylinux-AppImages/blob/main/useful-tools/quick-sharun.sh) to bundle your application with all its dependencies into a truly portable AppImage that works on any Linux system. Start with this [template](https://github.com/pkgforge-dev/TEMPLATE-AppImage).

-----------------------------------

### [Back to Index](#index)

-----------------------------------

### *Prerequisites*

You'll need:

- A Linux system (preferably Arch Linux for building) **do not use fedora or other distros that put 32bit libraries in `/usr/lib`**.
- Basic shell scripting knowledge
- The application you want to package (very preferably installed to /usr)

-----------------------------------

### [Back to Index](#index)

-----------------------------------

### *Basic workflow*

Creating an AppImage with quick-sharun involves these steps:

1. **Install your application** and its dependencies on your build system
2. **Download [quick-sharun.sh](https://github.com/pkgforge-dev/Anylinux-AppImages/blob/main/useful-tools/quick-sharun.sh)** from this repository
3. **Set environment variables** to configure `quick-sharun`
4. **Run quick-sharun** with your application's binary (and libraries) path to deploy.
5. **Generate the AppImage** with `--make-appimage` flag

That's it! The script will:

- Detect and bundle all required libraries (including those that are dlopened)
- Create a portable AppImage that works everywhere

-----------------------------------

### [Back to Index](#index)

-----------------------------------

### *Step-by-step example*

Let's create an AppImage for a simple application. Here's a minimal example:

```shell
#!/bin/sh
set -eux

ARCH="$(uname -m)"
SHARUN="https://raw.githubusercontent.com/pkgforge-dev/Anylinux-AppImages/refs/heads/main/useful-tools/quick-sharun.sh"

# Configure the AppImage
export ICON=/usr/share/icons/hicolor/256x256/apps/myapp.png
export DESKTOP=/usr/share/applications/myapp.desktop
export OUTPATH=./dist
export OUTNAME=myapp-"$ARCH".AppImage

# Install your application (example using pacman)
pacman -Syu --noconfirm base-devel wget myapp

# Download and run quick-sharun
wget --retry-connrefused --retry-on-http-error=429,500,502,503,504 --tries=30 "$SHARUN" -O ./quick-sharun
chmod +x ./quick-sharun

# Bundle the application
./quick-sharun /usr/bin/myapp

# Create the AppImage
./quick-sharun --make-appimage
```

**Using debloated packages** (smaller AppImages):

```shell
EXTRA_PACKAGES="https://raw.githubusercontent.com/pkgforge-dev/Anylinux-AppImages/refs/heads/main/useful-tools/get-debloated-pkgs.sh"

wget --retry-connrefused --retry-on-http-error=429,500,502,503,504 --tries=30 "$EXTRA_PACKAGES" -O ./get-debloated-pkgs.sh
chmod +x ./get-debloated-pkgs.sh

# Installs a debloated MESA, Vulkan, Qt, GTK, libicudata, and more
./get-debloated-pkgs.sh --add-mesa --prefer-nano

# Some apps might require these as well
./get-debloated-pkgs.sh --add-common --prefer-nano ffmpeg-mini intel-media-driver-mini
```

⚠️ `get-debloated-pkgs.sh` must run after any `pacman -S` command, otherwise `pacman` may replace the debloated packages. ⚠️

-----------------------------------

### [Back to Index](#index)

-----------------------------------

### *Configurable environment variables*

**Basic configuration:**

- `APPDIR`  - Where to build the AppDir (default: `$PWD/AppDir`).
- `ICON`    - Path to application icon.
- `DESKTOP` - Path to .desktop file.
- `OUTPATH` - Where to save the AppImage (default: `$PWD`).
- `OUTNAME` - Name of the output AppImage file. If not set the name from the `.desktop` file is used.

**Hooks:**

Hooks are scripts that solve common problems automatically. Add them using the `ADD_HOOKS` variable, each entry being colon separated:

```sh
ADD_HOOKS="self-updater.hook:fix-namespaces.hook"
```

All hooks are sourced by the generated `AppRun`. Older `.bg.hook` and `.src.hook` suffixes are only kept for compatibility, so new examples should use plain `.hook` names. **More info in** [hook-system.md](https://github.com/pkgforge-dev/Anylinux-AppImages/tree/main/useful-tools/hooks/hook-system.md)

**Deployment options:**

- `DEPLOY_OPENGL=1`   - Bundles OpenGL libraries (mesa). Enabled automatically in most cases.
- `DEPLOY_VULKAN=1`   - Bundles Vulkan libraries (mesa). Enabled automatically in most cases.
- `DEPLOY_PYTHON=1`   - Bundles the system Python installation (default: disabled). **needs to be set manually if needed.** You will also need to set `DEPLOY_QT`, `DEPLOY_GTK`, `DEPLOY_OPENGL`, etc. depending on the app requirements since there is no automatic detection for python scripts. See `quick-sharun --help` to know more about all the deployment options and settings.
- `DEPLOY_LOCALE=1`   - Deploys locale files (default: enabled).
- `ANYLINUX_LIB=1`    - Preloads library that fixes several common issues that affect AppImage (default: enabled).
- `GTK_FIX_NONSENSE=1` - Bundles a small shim that fixes several problems that affect GTK applications (default: disabled).
- `OPTIMIZE_LAUNCH=1` - Speeds up AppImage launch time using a DWARFS profile image (default: disabled). This is very similar to PGO optimizations in compilers. You often do not need to enable this, since DWARFS on its own is many times faster than SquashFS. In many cases, launch times are near-identical to those of native applications (±300 ms on a system with a 2016 CPU).
- `SQUASHFS_METADATA_SIDECAR=0` - Disables the fixed 128 KiB SquashFS metadata sidecar that `appimagetool` adds to the AppImage (default: enabled). The sidecar contains the `.DirIcon`, the `.desktop` file and a stub `AppRun`, so SquashFS-only thumbnailers and desktop integration tools work with the DwarFS payload.
- `STRACE_MODE=1` - Uses strace to find dynamically loaded libraries (default: enabled). To control which binaries are traced and with what flags, use `STRACE_BINARY` (space/newline-separated binary names) and `STRACE_FLAGS` instead of the old positional argument approach.
- `SCAN_COMMON_DLOPEN_LIBS=0` - Disables scanning ELF executables for common dlopened libraries (OpenGL/Vulkan, Wayland/X11 toolkit libs, PulseAudio, GLib) and deploying them (default: enabled).
- `STRIP=1` - Strips debug symbols to reduce size (default: enabled unless `NO_STRIP` is set)
- `LIBSYSTEMD_STUB=1` - Replaces the bundled `libsystemd` with the dummy stub from the sharun helper tarball (default: disabled). In many applications the only libraries that pull in libsystemd are `libdbus` and PulseAudio, where the stub is safe to use, but this must be checked per application before enabling it. **Opt-in only.**
- `LIBSNDFILE_STUB=1` - Forces the dummy `libsndfile` stub even when the automatic detection would not use it. Set it to `0` to always keep the real library. When unset, the stub is used only when `libpulsecommon` is the only deployed user of libsndfile. `libpulsecommon` only uses libsndfile for its `pa_sndfile_*` file I/O helpers, which are used by `pacat`/`paplay`/`pactl` and a few modules, not by the client API, so applications that only play audio through PulseAudio do not need it. This also avoids deploying opus, FLAC, mpg123, lame, vorbis and ogg.
- `DEBLOAT_LOCALE=1` - Removes unneeded locale files to reduce size (default: enabled)
- `QUICK_SHARUN_SKIP_DEPS_FOR` - Space/newline-separated list of library names to skip dependency deployment for (e.g., `libqgtk3.so`). By default `libqgtk3.so` is always included to avoid deploying GTK3 in Qt apps when `QT_QPA_PLATFORMTHEME=fusion` is set.
- `WITH_ZENITY_RS=1` - Bundles [zenity-rs](https://github.com/QaidVoid/zenity-rs) as `zenity`. This is used by applications that rely on zenity at runtime. zenity-rs is a small static drop-in replacement for zenity that supports all features from both zenity GTK3 and zenity GTK4, including those that were deprecated in the GTK4 version.
- `SKIP_INTEGRITY_CHECKS=1` - Skips the sha256 checks of the files that `quick-sharun` downloads (`sharun`, `appimagetool`, `onelf`, `cross-libc-dlopen` and `zenity-rs`). The checksums are pinned to specific release versions, so if you override any of the `SHARUN_LINK`, `APPIMAGETOOL_LINK`, `ONELF_LINK`, `CROSS_LIBC_DLOPEN_LINK` or `ZENITY_RS_LINK` variables with artifacts that do not match the pinned `*_SHA` values, the build fails unless this is set to `1`.

-----------------------------------

### [Back to Index](#index)

-----------------------------------

## *Understanding the approach*

This section explains the technical details and philosophy behind these AppImages. If you just want to create AppImages, the [Quick Start Guide](#quick-start-guide) above is all you need.

-----------------------------------

### [Back to Index](#index)

-----------------------------------

### *The problem*

For a long time the suggested practice to make AppImages has been to bundle most of the libraries an application needs but not all like libc, dynamic linker, and several more mentioned in the [exclude list](https://github.com/AppImageCommunity/pkg2appimage/blob/master/excludelist)

This approach has two big issues:

- It forces the developer to build on an old version of glibc to guarantee that the application works on most linux distros being used, because glibc sucks. This is especially problematic if your application needs something new like QT6 or GTK4 which is not available on such old distros.

- It also means the application cannot work on musl libc systems.

And the future stability isn't that great either, because glibc still sometimes breaks userspace with updates.

-----------------------------------

### [Back to Index](#index)

-----------------------------------

### *The solution*

- ~~Lets use a container~~ ❌ nope that has a bunch of limitations and weird quirks, [very bloated](https://imgur.com/a/appimage-vs-flatpak-size-comparison-QH1dPyb) and depends on unprivileged user-namespaces [which you cannot even rely on...](https://github.com/linuxmint/mint22-beta/issues/82). It's worth adding that there are some cases where containers are really the only viable option, especially with applications that depend on both 32 and 64 bit libs, in which doing this without a container is going to be a lot of pain, but yeah, always leave this as a last resort method.

- Compile statically! Sure, that works, go and compile all of kdenlive statically and get back to me once you get it done.

- Bundle every library the application needs and don't rely on the host libc. ✅

This is the solution, truly portable application bundles that have everything they need.

-----------------------------------

### [Back to Index](#index)

-----------------------------------

### *How does it work?*

**Note:** This section explains the technical implementation details. The `quick-sharun` script and `sharun` tool handle all of this automatically, so you don't need to do any of this manually. This is here for educational purposes.

1. First issue to overcome:

Since we are going to bundle our own libc, it means we cannot use the host dynamic linker even, which means we have to bundle our own `ld-linux/musl.so` and this has a problem, we cannot simply patch out binaries to use the bundled interpreter like `patchelf --set-interpreter '$ORIGIN/ld-linux.so'` because that `$ORIGIN` resolution is done by the interpreter itself.

**We can** have a relative interpreter like `./ld-linux.so`, the problem with this though is that we need to change the current working directory to that location for this to work. In other words, for AppImages, the current working directory will change to the random mountpoint of the AppImage and this is a problem if your application is a terminal emulator, that opens at the current working directory for example.

Instead we have to run the dynamic linker first, and then give it the binary we want to launch, which is possible, so our `AppRun` will look like this instead:

```shell
#!/bin/sh
CURRENTDIR="$(readlink -f "$(dirname "$0")")"

exec "$CURRENTDIR"/ld-linux-x86-64.so.2 "$CURRENTDIR"/bin/app "$@"
```

However this has a small issue that `/proc/self/exe` will be `ld-linux-x86-64.so.2` instead of the name of the binary we launched. For most applications, this isn't an issue, but when it is an issue, it is quite a big one. **Sharun fixes this problem** (see below), so we will continue with this approach to explain the rest.

2. Second issue to overcome:

Now that we have our own dynamic linker, how do we tell it that we want to use all the libraries we have in our own `lib` directory?

- `LD_LIBRARY_PATH` ❌ Nope, terrible idea. **NEVER USE THIS VARIABLE**, it causes a lot of headaches because it is inherited by child processes, which means everything being launched by our application will try to use our libraries, and this causes insanely broken behaviours that are hard to catch. [For example](https://github.com/zen-browser/desktop/issues/2748), this issue lasted several months and no one had an idea what was going on until I [removed](https://github.com/zen-browser/desktop/pull/6156/files) the usage of `LD_LIBRARY_PATH`, which the application didn't even need to have it set in this case. Also see: [LD_LIBRARY_PATH – or: How to get yourself into trouble!](https://www.hpc.dtu.dk/?page_id=1180)

- Lets set our rpath to be `$ORIGIN/path/to/libs`, totally valid! ☑️ However, a lot of the times, this is not done at compile time and instead it is done with `patchelf` in runtime. While doing it is fine 99% of the time, that 1% when it breaks something, it is very hard to catch what went wrong.

- Tell the dynamic linker to use our bundled libraries directly ✅ This is not well known, but the dynamic linker supports the `--library-path` flag, which behaves very similar to `LD_LIBRARY_PATH` without being a variable that gets inherited by other processes. It is the perfect solution we just needed, so our `AppRun` example will now look like this:

 ```shell
#!/bin/sh
CURRENTDIR="$(readlink -f "$(dirname "$0")")"

exec "$CURRENTDIR"/ld-linux-x86-64.so.2 \
 --library-path "$CURRENTDIR"/lib \
 "$CURRENTDIR"/bin/app "$@"
```

We need to bundle the libraries and dynamic linker and we are **almost** good to go! However, to be fully ready, we need to fix the following issues below… **Bundling all the needed libraries isn't as easy as just running `ldd` + `cp`**, so we need some more robust solution. Sharun handles this automatically (see below).

3. Third issue to overcome:

Lets make our application relocatable. Thankfully this is already possible with almost all applications, I often see developers adding exceptions to their applications to make them portable, **but they are rarely needed at all**, because we already have the **XDG Base dir specification** that helps a ton here: <https://specifications.freedesktop.org/basedir-spec/latest/>

Instead of hardcoding your application to look for files in `/usr/share`, you need to check `XDG_DATA_DIRS`, which very likely your application already does since common libraries already follow the specification.

Then in our `AppRun` we include our `share` directory in `XDG_DATA_DIRS`, issue solved ✅

Same way, the dependencies we bundle will almost always have means to make relocatable any support plugin/support file they need, just to give a few examples:

- `PERLLIB` for perl

- `GCONV_PATH` for glibc

- Qt has `QT_PLUGIN_PATH`, but it also has a different method to be relocatable by making a `qt.conf` file next to our qt app binary. **This is much better because this variable has similar issues to** `LD_LIBRARY_PATH`

- `PIPEWIRE_MODULE_DIR` and `SPA_PLUGIN_DIR` for pipewire.

- `VK_DRIVER_FILES` and `__EGL_VENDOR_LIBRARY_DIRS` for mesa (vulkan and opengl) 💪

And many many more!

But isn't this a lot of work to find and set all the env variables that my application needs? **Yes it is**

4. Fourth issue to overcome, I don't want to do any of this that's a lot of work.

-----------------------------------

### [Back to Index](#index)

-----------------------------------

### *Sharun*

There is a solution for this, originally made by @VHSGunzo called sharun. This project uses a [fork of sharun](https://github.com/pkgforge-dev/Anylinux-sharun).

<https://github.com/VHSGunzo/sharun>

- sharun is able to find all the libraries that your application needs, **including those that are dlopened**. It turns out that a lot of applications depend on dlopened libraries; those are the libraries that you cannot easily find with just `ldd`. **UPDATE:** Library deployment and strace-based dlopen detection have been integrated directly into `quick-sharun`, so there is no longer a separate deployment script — it all happens automatically when you run `quick-sharun`.

- sharun also detects and sets a ton of env variables that the application needs to work.

- it also fixes the issue of  `/proc/self/exe` being `ld-linux-x86-64.so.2` 👀 For this issue, what it does is it places all the shared libraries and binaries in `shared/{lib,bin}` and then hardlinks itself to the `bin` directory of our `AppDir`; then when you call `bin/app`, it automatically calls the bundled dynamic linker and runs the binary with the name of the hardlink, while giving the path to our bundled libraries with `--library-path`

- sharun also doubles as the `AppRun` and additional env variables can be added by making a `.env` file next to it.

Any application made with sharun ends up being able to work **on any linux distro**, be it ubuntu 14.04, musl distros and even directly in NixOS without any wrapper (non FHS environment).

-----------------------------------

### [Back to Index](#index)

-----------------------------------

## *Further considerations*

-----------------------------------

### *Isn't this very bloated?*

Not really, if your application isn't hardware accelerated, bundling all the libraries will usually only increase the size of the application by less than 6 MiB.

**UPDATE:** We are actually now able to build mesa without linking to LLVM, so AppImages are even smaller as a result, **fully hardware accelerated Qt/GTK apps can be made while being less than 35 MiB in the final size.**

For applications that are hardware accelerated, there is the problem that mesa links to `libLLVM.so`, which is a huge +130 MiB library that's used for a lot of things. Distros by default build it with support for the following:

```shell
AArch64
AMDGPU
ARM
AVR
BPF
Hexagon
Lanai
LoongArch
Mips
MSP430
NVPTX
PowerPC
RISCV
Sparc
SystemZ
VE
WebAssembly
X86
XCore
```

When for most applications you only need llvm to support AMDGPU and X86/AArch64.

We already make such version of llvm here: <https://github.com/pkgforge-dev/archlinux-pkgs-debloated> which reduces the size of libLLVM.so down to 66 MiB.

Such package and other debloated packages we have are used by [Goverlay](https://github.com/benjamimgois/goverlay), which results in a **50 MiB** AppImage that works on any linux system, which is surprisingly small considering this application bundles **Qt** and **mesa**  (vulkan) among other things.

-----------------------------------

### [Back to Index](#index)

-----------------------------------

### *What about nvidia?*

Nvidia releases its proprietary driver as a binary blob that is already widely compatible on its own, its only requirement is a new enough version of glibc, which the appimages made here will do as long as you build them on a glibc distro. Then you just need to add the nvidia icds to `VK_DRIVER_FILES` to be able to use it without problem.

If you don't have the proprietary nvidia driver, mesa already includes nouveau support for the few GPUs where this driver actually works (NVIDIA GTX 16 series or newer).

Goes without saying that sharun handles all of this already on its own.

-----------------------------------

### [Back to Index](#index)

-----------------------------------

## *Examples and templates*

### Demo examples

See the ready-to-use demo scripts in [`useful-tools/demo/`](https://github.com/pkgforge-dev/Anylinux-AppImages/tree/main/useful-tools/demo):

- [vkcube + glxgears](https://github.com/pkgforge-dev/Anylinux-AppImages/blob/main/useful-tools/demo/vkcube-glxgears-appimage.sh) - Bundles OpenGL and Vulkan test binaries
- [vkcube + glxgears (host drivers)](https://github.com/pkgforge-dev/Anylinux-AppImages/blob/main/useful-tools/demo/vkcube-glxgears-host-drivers-appimage.sh) - Same as above but ships zero gpu drivers, those get loaded from the host system at runtime via `USE_HOST_DRIVERS=1`
- [gtk3-demo](https://github.com/pkgforge-dev/Anylinux-AppImages/blob/main/useful-tools/demo/gtk3-demo-appimage.sh) - Simple GTK3 application
- [gtk4-demo](https://github.com/pkgforge-dev/Anylinux-AppImages/blob/main/useful-tools/demo/gtk4-demo-appimage.sh) - Simple GTK4 application
- [gtk4-demo (host drivers)](https://github.com/pkgforge-dev/Anylinux-AppImages/blob/main/useful-tools/demo/gtk4-demo-host-drivers-appimage.sh) - GTK4 demo shipping zero gpu drivers, those get loaded from the host system at runtime via `USE_HOST_DRIVERS=1`
- [qt6-dbus-demo](https://github.com/pkgforge-dev/Anylinux-AppImages/blob/main/useful-tools/demo/qt6-dbus-demo-appimage.sh) - Qt6 application with D-Bus
- [qt6-dbus-demo (host drivers)](https://github.com/pkgforge-dev/Anylinux-AppImages/blob/main/useful-tools/demo/qt6-dbus-demo-host-drivers-appimage.sh) - Qt6 demo shipping zero gpu drivers, those get loaded from the host system at runtime via `USE_HOST_DRIVERS=1`
- [xterm-demo](https://github.com/pkgforge-dev/Anylinux-AppImages/blob/main/useful-tools/demo/xterm-demo-appimage.sh) - Bundles xterm to test that `anylinux.so` cleans the environment of the shell spawned inside the terminal

### Real-world examples

Browse through our production AppImage repositories for more complex examples:

- [Cromite](https://github.com/pkgforge-dev/Cromite-AppImage/blob/7e3171f1b2a6138cb27a7309c1e386435ea1fe12/cromite-appimage.sh#L38-L59) - Chromium-based browser
- [Azahar](https://github.com/pkgforge-dev/Azahar-AppImage-Enhanced/blob/d2e97d16ebce1f421187b9887767e6660ac57dcb/azahar-appimage.sh#L73-L97) - Nintendo 3DS emulator
- [scrcpy](https://github.com/pkgforge-dev/scrcpy-AppImage/blob/97fb70cc3b2885753116f43d3f64106cae2227d1/scrcpy-appimage.sh#L11-L43) - Android screen mirroring
- [See all AppImages](https://github.com/pkgforge-dev/Anylinux-AppImages/blob/main/README.md#applications)
- **[And our template that greatly simplifies this!](https://github.com/pkgforge-dev/TEMPLATE-AppImage)**

-----------------------------------

### [Back to Index](#index)

-----------------------------------
