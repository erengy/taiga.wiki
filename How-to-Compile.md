Visual Studio 2013 project file is located at `<taiga>\project\vs2013\`. You can use the Express Edition, which is [freely available](http://www.visualstudio.com/downloads). Older versions (2010 and 2012) may not work due to lack of support for some C++11 features.

## Dependencies

### libcurl

To build the library:

1. Get the most recent stable version of [libcurl](http://curl.haxx.se)'s source code.
2. Open *Visual Studio Command Prompt* and go to `<curl>\winbuild\`.
  - Alternatively, run `cmd.exe` normally and execute `vcvarsall.bat`. Example location: `C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\vcvarsall.bat`
3. Run `nmake /f Makefile.vc mode=static RTLIBCFG=static VC=12`.
  - Change `VC=12` according to your VC version.
  - For the debug library, append `DEBUG=yes`.
4. Copy `<curl>\builds\libcurl-vc12-x86-release-static-ipv6-sspi-spnego-winssl\lib\` to `<taiga>\deps\lib\`.

More information can be found at `<curl>\winbuild\BUILD.WINDOWS.txt`.