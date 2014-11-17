#Building BibleTime Mobile for Android on Linux#

##Installing Required Software Tools##

General instruction from Qt are at: http://qt-project.org/doc/qt-5/androidgs.html


###Android SDK###

* Download the "Stand-alone SDK Tools" from https://developer.android.com/sdk/index.html

* Follow the installation instructions for the SDK. Suggested directory: /opt/android-sdk-linux

* These tools are 32 bit binaries and require extra libraries if you are running on a 64 bit linux. See the "Troubleshooting Ubuntu" tips for ubuntu help. To verify you have the right libraries installed run <ANDROID_SDK_DIR/platform-tools/adb and you should see usage text.

* Follow the instructions for "Adding SDK Packages". Make sure you have the latest "Android SDK Build-tools" and the latest "Android API" (currently API 21 - Android 5.0)

###Android NDK###

* Download the "Android NDK Tools" from http://developer.android.com/tools/sdk/ndk/index.html

* Follow the installation instructions for the NDK. Suggested directory: /opt/android-ndk-r10c 

###Apache ant###

* Install from your package manager.

###OpenJDK###

* Install from your package manager.

###Qt###

* Install Qt 5.3.2 or later from http://http://www.qt.io  (suggested directory /opt/qt532 or simular)

* Make sure to install the sources

* Open qtcreator from /opt/qt532/Tools/QtCreator/bin/qtcreator. From the "Tools > Options > Android" dialog, setup:

    JDK Location: /usr/lib/jvm/java-8-openjdk-amd64
    
    SDK Location: /opt/android-sdk-linux
    
    NDK Location: /opt/android-ndk-r10c
   
    Ant executable: /usr/bin/ant

    After applying these, check the "Build & Run" tab and check the "Kits, Auto-detected" for:

        Android for armeabi-v7a (GCC 4.9, Qt 5.3.2)

        Desktop Qt 5.3.2 GCC 64bit

##Installing Required Software Sources##
Choose a software source directory such as $HOME/sw. The software sources will be installed as directories in this directory. 


###BibleTime###

* Install the BibleTime source from https://github.com/bibletime/bibletime using git. The directory "bibletime" should be in the software source directory.

###Clucene###

* We use the clucene from Qt sources. Create a symbolic link from /opt/qt532/5.3/Src/qttools/src/assistant/3rdparty/clucene to the software source directory.

###Sword###

* Download sword from http://www.crosswire.org/sword/develop/index.jsp (current version is 1.7.3)

* untar it into the software source directory and rename the directory to "sword".
