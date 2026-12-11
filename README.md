# winter-darling

## About

`winter-darling` is a macOS runtime environment for Linux based on upstream
[Darling](https://github.com/darlinghq/darling), adding support for ARM64
(Apple Silicon) applications on x86-64 hosts through a JIT built on
[Dynarmic](https://github.com/lioncash/dynarmic), universal `arm64` runtime
slices, and desktop application compatibility improvements.

The submodules in `src/external` track upstream Darling components, and local
modifications to those submodules are maintained as patches in `patches/`.

## Getting the source and building

```sh
git clone https://github.com/v-t-r-gg/winter-darling.git
cd winter-darling
git submodule update --init --recursive
```

Apply the submodule patches in `patches/` before configuring (see
`patches/README.md` for patch management commands). On Fedora,
`sudo bash install-prereqs.sh` installs build prerequisites; on other Linux
distributions, install the equivalent development packages.

Configure with Clang and both ARM64 options:

```sh
mkdir build && cd build
cmake .. -DMLDR_ARM64=ON -DTARGET_arm64=ON \
    -DCMAKE_C_COMPILER=clang -DCMAKE_CXX_COMPILER=clang++
```

`MLDR_ARM64` links the CPU core from `src/boxarm` and its pinned Dynarmic into
`mldr`. `TARGET_arm64` adds ARM64 slices to Darling's own libraries, including
`dyld`, which ARM64 apps need ("No supported architecture found in fat binary"
without it). `make install` merges those ARM64 builds into the installed files
as `arm64` slices (see `src/arm64-slices`), so ARM64 apps need no separate
runtime folder. To build without ARM64 support and Dynarmic, leave both out and
set `-DMLDR_ARM64=OFF`.

Build and test the standalone BoxArm runner from the same source tree:

```sh
cmake -S src/boxarm -B build-boxarm
cmake --build build-boxarm
ctest --test-dir build-boxarm --output-on-failure
```

A Darling development build can use a separate BoxArm checkout via
`-DBOXARM_SOURCE_DIR=/path/to/boxarm`.

The ARM64 build requires CMake 3.16 or newer. With an installed build and
ARM64 copies of VLC and Sublime Text, run the app checks with an X server:

```sh
SUBLIME_SOFTWARE_RENDERING=1 xvfb-run -a tools/arm64-app-smoke.sh \
    /path/to/VLC /path/to/sublime_text
```

The smoke test uses fresh Darling prefixes and enables software rendering in
the Sublime test prefix when requested. To repeat the ARM64 run with memory
callbacks, set `BOXARM_NO_FASTMEM=1`. Use a thin ARM64 Sublime executable to
exercise BoxArm on x86-64 hosts, as Darling normally selects the native x86-64
slice from a universal executable on those hosts.

For ARM64 VLC on X11, use `--vout=macosx` in the app's Arguments setting if the
default OpenGL layer output displays only a thin strip.

Native Intel macOS apps can select the Wayland backend with
`DARLING_APPKIT_BACKEND=wayland` in the app environment. The container needs
access to the compositor socket and the app needs `WAYLAND_DISPLAY` and
`XDG_RUNTIME_DIR`. ARM64 apps under BoxArm use the X11 backend.

Set `DARLING_APPLE_WEBKIT=1` when running `rpm/build-fedora45.sh` to build the
optional `darling-webkit` RPM from upstream's Apple WebKit sources (using
upstream JavaScriptCore, ICU 78, and libc++ 19). The standard Fedora build uses
the WebKitGTK backend.

---

![Darling logo](https://darlinghq.org/img/darling250.png)

Darling is a runtime environment for macOS applications.

Please note that most GUI applications will not run at the moment.

## Build Instructions

For general build instructions, visit [Darling Docs](https://docs.darlinghq.org/build-instructions.html).

The graphical WebKit framework requires the WebKitGTK 4.1 runtime
(`libwebkit2gtk-4.1.so.0`) in the Linux environment that runs Darling.
Install `webkit2gtk4.1` on Fedora or `libwebkit2gtk-4.1-0` on Debian.

### Prefixes

Darling has support for DPREFIXes, which are very similar to WINEPREFIXes. They are virtual “chroot” environments with a macOS-like filesystem structure, where you can install software safely. The default DPREFIX location is `~/.darling`, but this can be changed by exporting an identically named environment variable. A prefix is automatically created and initialized on first use.

Please note that we use `overlayfs` for creating prefixes, and so we cannot support putting prefix on a filesystem like NFS or eCryptfs. In particular, the default prefix location won't work if you have an encrypted home directory.

### Hello world

Let's start with a Hello world:

```
$ darling shell echo Hello world
Hello world
```

Congratulations, you have printed Hello world through Darling's OS X system call emulation and runtime libraries.

### Installing software

You can install `.pkg` packages with the installer tool available inside shell. It is a somewhat limited cousin of OS X's installer:

```
$ darling shell
Darling [~]$ installer -pkg mc-4.8.7-0.pkg -target /
```

The Midnight Commander package from the above example is [available for download](https://darling-misc.s3.eu-central-1.amazonaws.com/mc-4.8.7-0.pkg).

You can uninstall and list packages with the `uninstaller` command.

### Working with DMG images

DMG images can be attached and detached from inside `darling shell` with `hdiutil`. This is how you can install Xcode along with its toolchain and SDKs (note that Xcode itself doesn't run yet):

```
Darling [~]$ hdiutil attach Xcode_7.2.dmg
/Volumes/Xcode_7.2
Darling [~]$ cp -r /Volumes/Xcode_7.2/Xcode.app /Applications
Darling [~]$ export SDKROOT=/Applications/Xcode.app/Contents/Developer/Platforms/MacOSX.platform/Developer/SDKs/MacOSX10.11.sdk
Darling [~]$ echo 'void main() { puts("Hello world"); }' > helloworld.c
Darling [~]$ /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin/clang helloworld.c -o helloworld
Darling [~]$ ./helloworld
Hello world
```

Congratulations, you have just compiled and run your own Hello world application with Apple's toolchain.

### Working with XIP archives

Xcode is now distributed in `.xip` files. These can be installed using `unxip`:

```
cd /Applications
unxip Xcode_11.3.xip
```
