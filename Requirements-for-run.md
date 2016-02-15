LanChat uses the following Qt modules (Qt 5.4.1 or greater):
* `QtCore`
* `QtGui`
* `QtNetwork`
* `QtWidget`

### For Windows (Windows 7 or later):
You can simple download Qt libraries hear:
* [qt-libs-x64.zip](http://gekus.ru/lanchat/releases/qt-libs-x64.zip) (7.5M) - for 64-bit version of Windows 
* [qt-libs-x86.zip](http://gekus.ru/lanchat/releases/qt-libs-x86.zip) (6.2M) - for 32-bit version of Windows

Or downdload full complect from [official Qt site](http://www.qt.io/download).

Additionally, you will need to install [Visual C++ Redistributable Packages for Visual Studio 2013](https://www.microsoft.com/en-US/download/details.aspx?id=40784).

### For Linux
You should use your system's packet manager (such as `apt-get` on `Ubuntu`) to install Qt libraries form official repository of your linux. For example, un `ubuntu` 14.x or greater:

`sudo apt-get install libqt5core5a libqt5gui5 libqt5widgets5 libqt5network5`

_Names of packages may be different on a different systems!_
