### [Home](https://github.com/OrangeLabsUK/2c/wiki/Home) > Android

# Installation

1) Android SDK 

> Download SDK http://developer.android.com/sdk/index.html

> Extract to ~/Dev/Android/android-sdk-mac_86

> Run 'android' from the tools directory

> Download all packages.

2) Android NDK

> Download NDK r5b http://developer.android.com/sdk/ndk/index.html

> Extract to ~/Dev/Android/android-ndk-r5b

3) Download Eclipse Classic (3.7.1 64bit) http://www.eclipse.org/downloads/

4) Install ADT in Eclipse.

> Help > Install New Software..

> https://dl-ssl.google.com/android/eclipse/

> Tick Developer Tools

> Select Next, install ignoring any security warnings, then restart Eclipse.

5) Set Eclipse Android SDK Path

> Eclipse > Preferences > Android

> Set SDK location to /Users/[username]/Dev/Android/android-sdk-mac_86

6) Install Sequoyah for NDK Support

> Help > Install New Software..

> http://download.eclipse.org/sequoyah/updates/2.0/

> Untick group items by category

> Tick Sequoyah Android Native Code Support

> Next, install, restart.

7) Set Eclipse Android NDK Path

> Eclipse > Preferences > Android > Native Development

> Set NDK location to /Users/[username]/Dev/Android/android-ndk-r5b

8) Settings

> Disable automatic building

> Disable code analysis to remove warnings from C code. (Eclipse > Preferences > C/C++ > Code Analysis > Untick all)

# Compatibility
Based off Android 2.2 (API Level 8)

Requires OpenGL ES 2.0

Verified to be functional on the following devices:

> Google Nexus S

> HTC Desire

> HTC Incredible S

> Samsung Galaxy S2

> Sony Xperia Play

# Building

### Release build
1) Application.mk

`# CCRelease: Turn these on for a release build`

`APP_OPTIM         	:= release`

`APP_ABI			+= armeabi-v7a`

2) jni/Source/Android.mk

`# CCRelease: Makes macros debugable`

`#LOCAL_CPPFLAGS  += -g3`

`# CCRelease: We don't need accurate floating point maths, do we?`

`LOCAL_CPPFLAGS  += -ffast-math`

`LOCAL_CPPFLAGS  += -O3 -funroll-loops -DFPM_ARM`

3) CCPlatform.h

`// CCRelease: Remove for release build`

`//#define DEBUGON`

4) AndroidManifest.xml

Debuggable = false


5) Sign application

http://developer.android.com/guide/publishing/app-signing.html#ExportWizard

# Eclipse

### Disable Syntax Error Check in Eclipse
Preferences>General>Editors>Text Editors>Annotations>C/C++, and uncheck all the boxes.