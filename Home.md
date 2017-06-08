# Welcome to the PyQt Tips Wiki

This Wiki is for you if you want to develop cross-platform (Windows/Mac/Linux) applications with PyQt. It summarises things I had to learn the hard way while developing my file manager, [fman](https://fman.io).

## Basics

### (Py)Qt version

Don't use the latest and greatest as Qt has a reputation for having unstable .0 releases. For instance, at the time of this writing the most recent version of Qt is 5.9.0 but I'm using 5.6.2 because it has fewer bugs and is more stable.

### (Py)Qt licensing

I'm not a lawyer so take this with a grain of salt. Qt is licensed under the LGPL which lets you use it as a library. PyQt on the other hand is licensed under the GPL. If you are developing a commercial app, you thus need to purchase a commercial license for PyQt, but can use Qt (without having to pay) under the LGPL. My PyQt license costs £350 - per year. It was not clear to me from PyQt's purchasing page that you have to pay every year. Oh well.

### Packaging your app
There are several frameworks for turning Python code into standalone applications that you can distribute to your users. The best option I have found for cross-platform PyQt applications is [PyInstaller](http://www.pyinstaller.org/). I highly recommend you use it. It supports PyQt out of the box, works well across platforms and is actively maintained.

Other options:

* bbfreeze does not support Python 3 and is unmaintained.
* py2app is "not moving forward" because the author lacks the time.
* cx_Freeze was last updated 18 months ago.
* pyqtdeploy involves a Qt-based build process. Its GUI helper crashed when I tried to set up the (comprehensive) configuration.

### Fine tuning

* [[Disabling window animations on Mac|Disabling-window-animations-on-Mac]]