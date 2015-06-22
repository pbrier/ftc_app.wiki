In order to use an android device for the FTC robot competition it needs to meet certain specifications. Unfortunately it is not always clear from the available documentation if your device is suitable to use as DriverStation or RobotController. Here are some pointers.

# Android
Minimum version is KitKit (Android 4.4.1, SDK API level 16). But depending on the device and exact version there may be incompatibilities.

Andoid *Root access* is not required, but certain features (like changing the Wifi-Direct channel) might depend on it and do not work if you do not have root access to your phone.

Looking at [this](https://developer.android.com/about/dashboards/index.html) link you will see what versions of Android are commonly used at at the moment. It seems the (declining) "Jellybean" and (rising) "KitKat" share is more or less equal at the moment, and "Lolipop" is starting to gain momentum.  

# WifiDirect

This is required for both the robotController and DriverStation. Most modern phones and tablets seem to support this. Unfortunately we have not yet got it working on Android-x86. If it is supported on Android for RaspberryPi still needs to be investigated. That would also depend on the Wifi stick used. To be investigated.

# USB OTG

Usb On The Go allows your phone to act as USB host controller. This is required for both the DriverStationApp (to access the game controllers via USB) and the RobotController (To connect to the ModernRobotics USB devices). Most modern phones and tablets support this feature. A special *USB OTG Cable* is required. An USB HUB may also be required to connect more than one device (e.g. two controllers).

# Gamepad Controllers

The DriverStation Application needs one or two game controllers. The Application has a selection of 3 different controllers

1. Logitech F310 controller
2. Microsoft Xbox 360
3. Generic Android Gamepad

The USB support for the 1st 2 gamepads is included in the DriverStation Application. However, it needs USB OTG support and an appropriate android version to work. It seems there are some issues with certain devices and older android versions.


  

