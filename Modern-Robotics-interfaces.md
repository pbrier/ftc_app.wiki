The modern Robotics interafaces for FIRST FTC are USB connected devices.

See: http://modernroboticsinc.com/

They seem to be based on the "old" I2C connected HiTecnic devices. Instead of I2C, an USB connection is used. But the internal logic seems to be similar
1. Microcontroller inside
2. Serial Link (a FTDI USB-->SERIAL uart chip is used)
3. Register based access to servo and motor functions

They do claim to have galvanically isolated the USB and driver side of the device. This is most likely done on the Serial *RX* and *TX* lines.

The power module includes a HUB Hub, but also has a microcontroller and FTDI chip inside. This is used to measure the DC voltage.

The legacy controller is configured to drive up to 6 legacy I2C and sensor devices.

**USB ID**

USB device ID [According to Android manifest XML in the FTC Robot Application](https://github.com/ftctechnh/ftc_app/blob/master/FtcRobotController/src/main/res/xml/device_filter.xml):

```VID=0x0403 (FTDI), PID=0x6001 (FT232BL)```

Datasheet of this device:

http://www.ftdichip.com/Support/Documents/DataSheets/ICs/DS_FT232BL_BQ.pdf

**Android**

The FTC RobotController app uses the FTDI Android driver. See this 
[User Manual](http://www.ftdichip.com/Support/Documents/AppNotes/AN_233_Java_D2xx_for_Android_API_User_Manual.pdf) and this
[Technical note](http://www.ftdichip.com/Support/Documents/TechnicalNotes/TN_147_Java_D2xx_for_Android.pdf)

**FTC Software HardwareMap**
Lets follow the route from the hardware map into the actual device:

`motorRight = hardwareMap.dcMotor.get("motor_2");`

This retrieves a DC motor. Assuming the DC motor is a legacy DC motor connected to a ModernRobotics Legacy 
controller, this follows the route: `public class DcMotor` wich has a constructor `public DcMotor(DcMotorController controller, int portNumber)` 

In our example the `DcMotorController` is of type `ModernRoboticsNxtDcMotorController`

This is defined as:

```public class ModernRoboticsNxtDcMotorController implements PortReadyCallback, DcMotorController```

This has a `private final ModernRoboticsUsbLegacyModule a` that is used for the communication.

```public class ModernRoboticsUsbLegacyModule extends ModernRoboticsUsbDevice implements LegacyModule```

So all ModernRobotic devices are created equally:

```public abstract class ModernRoboticsUsbDevice implements Callback```

Each `ModernRoboticsUsbDevice` contains a:

```protected ReadWriteRunnable readWriteRunnable;```

And in the ``ReadWriteRunnable`` the actual reading/writing is done synchronously:

```
public class ReadWriteRunnable implements SyncdDevice, Runnable {
    public ReadWriteRunnable(SerialNumber serialNumber, FT_Device device, int length,
                             ReadWriteRunnable.Callback callback) { }
    public void write(int address, byte data) { this.readWriteRunnable.write(address, data); }
    public byte read(int address) { return this.readWriteRunnable.read(address); }
```

The `FT_Device` (The FTDI Devicedriver) is the final destination of the read/write calls. 

**ModernRoboticsUsbDevice protocol**

All these devices are implemented in a same fashion as the original Hitechnic controllers. (no coincidence as they are manufactured by the same company:Dataport Systems inc. or some new incarnation of this company). The devices implement a memory map with registers that control certain functions of the device. The registers can be written or read by the host using a serial protocol.

**Protocol**

1. Read a register

2. Write a register

**Register map**

From the classes we can reconstruct the memory map of the devices.

For the USB legacy controller we have the following registermap


```
ADDRESS_BUFFER_STATUS = 3
ADDRESS_ANALOG_PORT_S0 = 4
ADDRESS_ANALOG_PORT_S1 = 6
ADDRESS_ANALOG_PORT_S2 = 8
ADDRESS_ANALOG_PORT_S3 = 10
ADDRESS_ANALOG_PORT_S4 = 12
ADDRESS_ANALOG_PORT_S5 = 14
ADDRESS_I2C_PORT_SO = 16
ADDRESS_I2C_PORT_S1 = 48
ADDRESS_I2C_PORT_S2 = 80
ADDRESS_I2C_PORT_S3 = 112
ADDRESS_I2C_PORT_S4 = 144
ADDRESS_I2C_PORT_S5 = 176
OFFSET_I2C_PORT_MODE = 0
OFFSET_I2C_PORT_I2C_ADDRESS = 1
OFFSET_I2C_PORT_MEMORY_ADDRESS = 2
OFFSET_I2C_PORT_MEMORY_LENGTH = 3
OFFSET_I2C_PORT_MEMORY_BUFFER = 4
OFFSET_I2C_PORT_FLAG = 31
```
We can see from this map that 32 bytes are reserved per I2C output port. Within these 32 bytes we have 6 fixed registers at different offsets: The `MODE`, `I2C_ADDRESS`, `MEMORY_ADDRESS`, `LENGTH` and `FLAG` registers. The remainder of the buffer (starting at offset 4, upto offset 30) is reserved for the read/write data of the I2C transaction.


 
