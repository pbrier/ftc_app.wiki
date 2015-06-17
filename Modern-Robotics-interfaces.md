The modern Robotics interafaces for FIRST FTC are USB connected devices.

See: http://modernroboticsinc.com/

They seem to be based on the "old" I2C connected HiTecnic devices. Instead of I2C, an USB connection is used. But the internal logic seems to be similar
1. Microcontroller inside
2. Serial Link (a FTDI USB-->SERIAL uart chip is used)
3. Register based access to servo and motor functions

They do claim to have galvanically isolated the USB and driver side of the device. This is most likely done on the Serial *RX* and *TX* lines.

The power module includes a HUB Hub, but also has a microcontroller and FTDI chip inside. This is used to measure the DC voltage.

The legacy controller is configured to drive up to 6 legacy I2C and sensor devices.

# USB ID

USB device ID [According to Android manifest XML in the FTC Robot Application](https://github.com/ftctechnh/ftc_app/blob/master/FtcRobotController/src/main/res/xml/device_filter.xml):

```VID=0x0403 (FTDI), PID=0x6001 (FT232BL)```

Datasheet of this device:

http://www.ftdichip.com/Support/Documents/DataSheets/ICs/DS_FT232BL_BQ.pdf
