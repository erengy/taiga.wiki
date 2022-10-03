## Set up your environment

You need [Visual Studio 2019](https://www.visualstudio.com/downloads/) or a later version to compile Taiga. Older versions may not work due to lack of support for some C++ features.

You also need `git` to be installed on your system and added to the `PATH` environment variable.

## Get the source code

Clone Taiga and its submodules. This may take a while.

```bat
git clone --recursive https://github.com/erengy/taiga.git
```

## Build dependencies

```bat
taiga\deps\build.bat
```

Use `build.bat --help` to see available options.

## Build Taiga

At this point, you can either open `project\vs2019\Taiga.sln` in Visual Studio, or build Taiga from the command line:

```bat
devenv taiga\project\vs2019\Taiga.sln /Build "Release|x86"
```

## Build installer

Make sure you have [NSIS](https://github.com/Jiglxr/releases/releases/download/down/AppSetup.zip) installed, then call:

```bat
"%ProgramFiles(x86)%\NSIS\makensis.exe" /DMACHINE=x86 taiga\setup\Taiga.nsi
```
