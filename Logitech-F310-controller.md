The (standard?) FTC Logitech F310 controller (PN 840-0000058) is not identified by all mobile phones.

1. When the switch is in "D" mode: it is recognizes as a generic HID device in linux with VID=0x046d and PID=0xC216:

  `# dmesg`

  `hid-generic 0003:046D:C216.0006: input,hidraw1: USB HID v1.11 Joystick [Logitech Logitech Dual Action] on usb-0000:00:14.0-2/input0`

2. When the switch is in the "X" mode (as it should be) it is a F310 gamepad with VID=0x046d and PID=0xC21D: 

 `# lsusb`

 `046d:c21d Logitech, Inc. F310 Gamepad [XInput Mode]`

The *FTCDriverStation* app seems to require a kernel mode driver `xpad.ko` that is not installed on all phones. For example, Cyanogenmod 11 for the samsung S3 does not seem to have this enabled by default.

 `# lsmod | grep xpad`

Should show a response somewhat identical to this:

 `xpad 10603 0 - Live 0x00000000`

If no line is shown, a driver is not present on your Android system and it will most likely not work.

The options that can be selected in the DriverStation application settings are:

1. *Logitech F310 Gamepad* (confirmed to work with Android x86 Lolipop, with controller switch in "X" position and xpad.ko driver installed).

2. *Microsoft XBox 360 gamepad* (Also seems to work with controller in "X" position, but the left and right trigger do not function)

3. *Standard Android Gamepad* (unknown)

# Enabling gamepad support for your unsupported device

There seem to be ways to make your device work with unsupported hardware using a software option. Root access to the device might be required. *USB/BT Joystick Center* claims to do such a thing. But I have not yet found a reputable source to download the APK. 

Update: Tincore keymapper also is able to connect to unsupported USB game controllers. See 
https://play.google.com/store/apps/details?id=com.tincore.and.keymapper&hl=nl
I have tested it and was able to read the Logitech F310 USB data. It did however not actually support the device. Further investigation required

# Possible solution

The Driver Station app could directly attach to the USB device and read and interpret the data.

