# Welcome to the PyQt Resources Wiki

This Wiki is for you if you want to develop cross-platform (Windows/Mac/Linux) applications with PyQt. It summarises things I had to learn the hard way while developing my file manager, [fman](https://fman.io?s=gp).

## Important update!
Since the original creation of this Wiki, I have open sourced my solutions to much of the issues below in one cohesive framework. It saves you literally months of development work. [Check it out!](https://github.com/mherrmann/fbs)

## Basics

### (Py)Qt version

Don't use the latest and greatest as Qt has a reputation for having unstable .0 releases. For instance, at the time of this writing the most recent version of Qt is 5.9.0 but I'm using 5.6.2 because it has fewer bugs and is more stable.

### (Py)Qt licensing

I'm not a lawyer so take this with a grain of salt. Qt is licensed under the LGPL which lets you use it as a library. PyQt on the other hand is licensed under the GPL. If you are developing a commercial app, you thus need to purchase a commercial license for PyQt, but can use Qt (without having to pay) under the LGPL. My PyQt license costs £350 - per year. It was not clear to me from PyQt's purchasing page that you have to pay every year. Oh well.

### Building for multiple OSs
I develop fman on a 2017 Dell XPS running Ubuntu 16.04. To build and test for the other OSs, I use virtual machines and Docker images. I have a Windows 7 VM and a macOS VM. When I release a new version, I first build in an Arch Docker Image. If all is well there, I release on a Ubuntu 12 Docker image. Then, I launch the Win 7 VM and kick off the release there. Finally, I usually build in the macOS VM. You can see a video of this entire process [here](https://youtu.be/uhIj9B2At28).

**Hint for Linux:** Build your app on the earliest version of the distro you wish to support. That's why I'm using Ubuntu 12 and not (eg.) 16. The reason is that apps built on 12 are likely to work on 16, but not the other way around.

### Packaging your app
There are several frameworks for turning Python code into standalone applications that you can distribute to your users. The best option I have found for cross-platform PyQt applications is [PyInstaller](http://www.pyinstaller.org/). I highly recommend you use it. It supports PyQt out of the box, works well across platforms and is actively maintained.

Other options:

* [bbfreeze](https://pypi.python.org/pypi/bbfreeze/) does not support Python 3 and [is unmaintained](https://github.com/schmir/bbfreeze).
* [py2app](https://pythonhosted.org/py2app/) is "not moving forward" because the author [lacks the time](https://bitbucket.org/ronaldoussoren/py2app/issues/203/will-you-accept-my-pull-request).
* [cx_Freeze](http://cx-freeze.sourceforge.net/) has long periods without updates.
* [py2exe](http://www.py2exe.org/) is Windows-only and [does not support Python >= 3.5](https://stackoverflow.com/questions/32963057/is-there-a-py2exe-version-thats-compatible-with-python-3-5).
* [pyqtdeploy](https://riverbankcomputing.com/software/pyqtdeploy/) involves a Qt-based build process. Its GUI helper crashed when I tried to set up the (comprehensive) configuration.

### Automatic updates
There is no single good cross-platform technology for automatic updates. If you want your app to be able to auto-update itself, you need to pick a different technology for each OS. There is one library called [Esky](https://github.com/cloudmatrix/esky) for auto-updating Python applications across OSs. But it doesn't work well and is unmaintained. I recommend:

* [Sparkle](https://sparkle-project.org/) on Mac. Useful snippet for interfacing with it from Python [here](https://fman.io/blog/codesigning-and-automatic-updates-for-pyqt-apps/?s=gp#sparkle-for-pyqt-apps).
* [Google Omaha](https://fman.io/blog/google-omaha-tutorial/?s=gp) on Windows
* [fpm](https://github.com/jordansissel/fpm) for creating packages for the update managers of the various Linux distributions. For instance, you can use it to create a .deb file for Debian/Ubuntu, or .pkg.tar.xz for Arch Linux.

### Code signing
Most OSs require application binaries to be code signed to verify that they were not tampered with. For instance, on Windows 10, your users will get a message similar to the following if you don't sign your app:

![](https://www.howtogeek.com/wp-content/uploads/2012/09/image47.png)

**Windows:** The cheapest option seem to be the Class 2 certificates from [StartSSL](https://www.startssl.com/). They give you a `.pfx` file. You then basically run Windows' `signtool.exe` with this `.pfx` file for each of the executable files in your application. You can find a Python snippet for performing the necessary steps [here](https://github.com/mherrmann/pyqt-resources/blob/master/snippets/codesigning_windows.py).

**Mac:** You get the certificate from Apple, by joining their Developer program. It's EUR 99 per year. You then use this command to sign your `.app` / `.dmg` files:

    codesign --deep --verbose -s "Developer ID Application: Michael Herrmann" target/fman.app
    codesign --verbose -s "Developer ID Application: Michael Herrmann" target/fman.dmg

**Linux**: You normally use a GPG key to sign your apps.

### Browsing Qt's source code
When working with (Py)Qt for a while, it's not unlikely you'll want to read its source code to figure out how something is implemented (or why it isn't working as you expect). The easiest way to do this is to download the source release of Qt, extract it and then open the _entire_ folder with Sublime Text (in fman you can do this by pressing F4 on the folder with the sources). Then, you can use Sublime Text's `Ctrl/Cmd+P` to very quickly jump to the definition of a class. For instance, to open the source code for QLineEdit, type `qlineedit.cpp` into Sublime Text.

### Fine tuning

* [[Disabling window animations on Mac|Disabling-window-animations-on-Mac]]
* [Make launching your app when it's already open bring it to the foreground on Mac](https://github.com/fman-users/fman/issues/4)
* [Gracefully handle Ctrl+C](https://stackoverflow.com/a/37229299/1839209)
* [Get full tracebacks](https://fman.io/blog/pyqt-excepthook/)