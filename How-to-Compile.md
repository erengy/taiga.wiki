### Requirements
- A copy of Visual Studio, freely available here: http://www.visualstudio.com/downloads

### Building
1. Clone Taiga.
```sh
git clone https://github.com/erengy/taiga.git
```
2. Move into Taiga directory
```sh
cd taiga
```
3. Pull all linked sub-module's.
```sh
git submodule update --init --recursive
```
4. Move out of Taiga directory.
```sh
cd ../
```
5. Clone Curl.
```sh
git clone https://github.com/curl/curl.git
```
6. Move into curl folder.
```sh
cd curl/winbuild
```
7. Open the Developer Command Prompt.
```sh
%comspec% /k ""C:\Program Files (x86)\Microsoft Visual Studio 14.0\Common7\Tools\VsDevCmd.bat""
```
8. Build Curl.
`Note:` If wanting to build for debug: append `DEBUG=yes`
```sh
nmake /f Makefile.vc mode=static RTLIBCFG=static VC=14
```
9. Copy Curl Lib to Taiga.
`Note:` If wanting to build for debug: change `release` to `debug`.
```sh
xcopy /s ..\builds\libcurl-vc14-x86-release-static-ipv6-sspi-winssl\lib ..\..\taiga\deps\lib\
```
10. Open `taiga\project\vs2015\Taiga.vcxproj` and build for either Debug or Release.
