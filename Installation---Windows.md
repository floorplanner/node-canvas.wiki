## Dependencies

Building the node-canvas module requires:

1. A global installation of [node-gyp](https://github.com/TooTallNate/node-gyp), which requires:
  - Python 2.7 for Windows
  - Microsoft Visual C++ 2010 or later
2. GTK 2
3. For optional JPEG support (pending [#458](https://github.com/Automattic/node-canvas/pull/458)): libjpeg-turbo

## 1. Installing node-gyp

- Run the latest [2.7.x Python installer](http://www.python.org/getit/) (`v3.x.x` is _**not**_ supported).
- Install Visual Studio. [Community](https://go.microsoft.com/fwlink/?LinkId=532606&clcid=0x409) and [Express](https://go.microsoft.com/fwlink/?LinkId=615464&clcid=0x409) are both free. Community is a bigger installation but provides more features; Express is sufficient. When installing, ensure that you select the option for C++ support. You can also try the C++ Build Tools as described [here](https://github.com/nodejs/node-gyp/issues/629#issuecomment-153196245).
- Install node-gyp globally with `npm install -g node-gyp`.

*Notes:*

- We've tested Visual Studio 2010, 2013 and 2015, x86 and x64.
- Ensure the Python directory (e.g `C:\Program Files\Python`) is available in `PATH`.
- You can force gyp to use a specific edition of VS, by providing a `--msvs_version=2013` hint to `npm install canvas` (if you're installing from scratch) or `node-gyp rebuild` (if you're building node-canvas).
- If anything goes wrong, please refer to the [node-gyp documentation](https://github.com/TooTallNate/node-gyp#installation).

## 2. Installing GTK 2

You will need the [cairo](http://cairographics.org) library which is bundled in GTK. Download the GTK 2 bundle for [Win32](http://ftp.gnome.org/pub/GNOME/binaries/win32/gtk+/2.24/gtk+-bundle_2.24.10-20120208_win32.zip) or [Win64](http://ftp.gnome.org/pub/GNOME/binaries/win64/gtk+/2.22/gtk+-bundle_2.22.1-20101229_win64.zip). Unzip the contents in `C:\GTK`.

*Notes:*

- Both GTK and Node.js need either be 64bit or 32bit to compile successfully.
- Download GTK 2, _**not GTK 3**_, which is missing the required libpng. If you get linker errors you've most likely picked the wrong bundle.
- If you use a different location than `C:\GTK`, add a `GTK_Root` argument to `npm install` or `node-gyp rebuild`. For example: `node-gyp rebuild --GTK_Root=C:\somewhere\GTK`.

## 3. Installing libjpeg-turbo

Download the latest [libjpeg-turbo SDK for Visual C++](http://sourceforge.net/projects/libjpeg-turbo/) (currently `libjpeg-turbo-1.4.0-vc.exe`) and install to its default location (`C:\libjpeg-turbo` if 32bit or `C:\libjpeg-turbo64` if 64bit).

*Notes:*

- Both libjpeg-turbo and Node.js need either be 64bit or 32bit to compile successfully.
- If you use a different location, add `jpeg_root` and `with_jpeg` arguments to `npm install` or `node-gyp rebuild`. For example: `node-gyp rebuild --jpeg_root=c:\somewhere\libjpeg-turbo --with_jpeg=true`.

## Build instructions

In the root of the node-canvas module you may use node-gyp to build the native module:

    node-gyp rebuild