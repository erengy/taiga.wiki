Visual Studio 2015 project file is located at `<taiga>\project\vs2015\`. You can use the Community edition, which is [freely available](http://www.visualstudio.com/downloads). Older versions may not work due to lack of support for some C++ features.

## Dependencies

### libcurl

To build the library:

1. Get the source code for the most recent stable version of [libcurl](https://curl.haxx.se/download.html).
2. Open *Visual Studio Command Prompt* and go to `<curl>\winbuild\`.
  - Alternatively, run `cmd.exe` normally and execute `vcvarsall.bat`. Example location: `C:\Program Files (x86)\Microsoft Visual Studio 14.0\VC\vcvarsall.bat`
3. Run `nmake /f Makefile.vc mode=static RTLIBCFG=static VC=14`.
  - Change `VC=14` according to your Visual Studio version.
  - For the debug library, append `DEBUG=yes`.
4. Copy `<curl>\builds\libcurl-vc14-x86-release-static-ipv6-sspi-winssl\lib\` to `<taiga>\deps\lib\`.

More information can be found at `<curl>\winbuild\BUILD.WINDOWS.txt`.