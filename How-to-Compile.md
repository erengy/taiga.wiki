## Set up your environment

You need [Visual Studio Community 2017](https://www.visualstudio.com/downloads/) or a later version to be able to compile Taiga. Older versions may not work due to lack of support for some C++ features.

You also need `git` to be installed on your system and added to the `PATH` environment variable.

## Get the source code

Clone Taiga and its submodules. This may take a while.

```bat
git clone --recursive https://github.com/erengy/taiga.git
```

## Build dependencies

Go to the `deps` directory and execute `build.bat`, providing an argument according to your Visual Studio version (`15` for VS2017, `14` for VS2015). You may leave out the version argument so that your Visual Studio installation is located automatically using [vswhere](https://github.com/Microsoft/vswhere/), if available.

```bat
cd taiga\deps\
build.bat 15
```

## Build Taiga

Open `taiga\project\vs2017\Taiga.vcxproj` and build for Debug and Release configurations.
