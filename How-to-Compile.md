## Set up your environment

You need [Visual Studio Community 2015 with Update 3](https://www.visualstudio.com/downloads) or a later version to be able to compile Taiga. Older versions may not work due to lack of support for some C++ features.

You also need `git` to be installed on your system and added to the `PATH` environment variable.

## Get the source code

Clone Taiga and its submodules. This may take a while.

```bat
git clone --recursive https://github.com/erengy/taiga.git
```

## Build dependencies

Go to the `deps` directory and execute `build.bat`. Note that you may need to modify this file according to your Visual Studio version.

```bat
cd taiga\deps\
build.bat
```

## Build Taiga

Open `taiga\project\vs2015\Taiga.vcxproj` and build for Debug and Release configurations.
