These instructions are for v2, which is currently in development. See [early revisions](https://github.com/erengy/taiga/wiki/How-to-Compile/34ab9a2f6d8f3a9a8da9dca2a113626d3032cfb3) for building v1.

## Set up your environment

Dependencies:

- `CMake >= 3.21`
- `MSVC >= 19` (or another compiler with C++23 support)
- `Qt >= 6.10`

### Windows

Download [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/) to install the latest MSVC compiler and Windows 11 SDK.

Install Qt using the [official installer](https://www.qt.io/download-dev) (requires an account) or [aqt](https://github.com/miurahr/aqtinstall):

- When using the official installer, be sure to manually include the `MSVC 2022 64-bit` binaries, as only the MinGW version is included by default. To ensure cmake can find the installation, you may add the location to your PATH, set the `%QTDIR%` environment variable, or pass it to cmake using the DCMAKE_PREFIX_PATH option. This must be the msvc2022_64 directory and not the root of the QT installation.
- Example usage of aqt: `aqt install-qt windows desktop 6.10.3 win64_msvc2022_64 -m qtimageformats`

You also need `git` to be installed on your system and added to the `PATH` environment variable.

## Get the source code

```bat
git clone --recursive https://github.com/erengy/taiga.git
cd taiga
```

## Configure and build

```bat
cmake -B build/msvc-x64 -DCMAKE_BUILD_TYPE=msvc-x64-release
cmake --build build/msvc-x64 --config RelWithDebInfo --target taiga
```

Use `cmake --list-presets` or `cmake --build --list-presets` to see available presets.

## Deploy

Use [`windeployqt`](https://doc.qt.io/qt-6/windows-deployment.html) to copy Qt-related dependencies required to run the application:

```bat
%QTDIR%/bin/windeployqt.exe --release bin/RelWithDebInfo/Taiga.exe
```
