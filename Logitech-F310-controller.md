# Logitech F310 controller - (PN 840-0000058)

1. When the switch is in "D" mode: it is recognizes as a generic HID device in linux with PID=0xC216:

  `# dmesg`

  `hid-generic 0003:046D:C216.0006: input,hidraw1: USB HID v1.11 Joystick [Logitech Logitech Dual Action] on usb-0000:00:14.0-2/input0`

2. When the switch is in the "X" mode (as it should be) it is a F310 gamepad with PID=0xC21D: 

 `# lsusb`

 `046d:c21d Logitech, Inc. F310 Gamepad [XInput Mode]`
