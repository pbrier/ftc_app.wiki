The modern Robotics interafaces for FIRST FTC are USB connected devices.

See: http://modernroboticsinc.com/

They seem to be based on the "old" I2C connected HiTecnic devices. Instead of I2C, an USB connection is used. But the internal logic seems to be similar

1. Microcontroller inside

2. Serial Link (a FTDI USB<-->SERIAL chip is used)

3. Register based access to servo and motor functions

They do claim to have galvanically isolated the USB and driver side of the device. This is most likely done on the Serial *RX* and *TX* lines.

The power module includes a HUB Hub, but also has a micro controller and FTDI chip inside. This is used to measure the DC voltage.

The legacy controller is configured to drive up to 6 legacy I2C and sensor devices.

**USB ID**

USB device ID [According to Android manifest XML in the FTC Robot Application](https://github.com/ftctechnh/ftc_app/blob/master/FtcRobotController/src/main/res/xml/device_filter.xml):

```VID=0x0403 (FTDI), PID=0x6001 (FT232BL)```

The devices are uniquely identified by their FTDI serial number. The type of the device is identified by reading the first 3 register bytes from the the device (see **read a register** further on) by sending the 5 byte read command reading the 5 byte response, followed by the 3 byte of data. This data is compared with these values:

```
int MFG_CODE_MODERN_ROBOTICS = 77;
int DEVICE_ID_DC_MOTOR_CONTROLLER = 77;
int DEVICE_ID_SERVO_CONTROLLER = 83;
int DEVICE_ID_LEGACY_MODULE = 73;
```

`byte[1]` is checked for `MFG_CODE_MODERN_ROBOTICS` (77) and `byte[2]` should be `73`, `77`, or `83` or it is an unknown device.

Datasheet of this device:

http://www.ftdichip.com/Support/Documents/DataSheets/ICs/DS_FT232BL_BQ.pdf

**Android**

The FTC RobotController app uses the FTDI Android driver. See this 
[User Manual](http://www.ftdichip.com/Support/Documents/AppNotes/AN_233_Java_D2xx_for_Android_API_User_Manual.pdf) and this
[Technical note](http://www.ftdichip.com/Support/Documents/TechnicalNotes/TN_147_Java_D2xx_for_Android.pdf)

**Serial settings**

The FTDI device is initialized using a baudrate of 250kpbs (250000bps), 8 bits, 1 stopbit, no parity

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

The ```ReadWriteRunnable`` implements a synchronous communication loop. It buffers all the reads/writes (local copies of the registers are returned on `read`, and `write` stores data in the local copy). In the continuous communication loop this local copy is written and read back via the `FT_Device`.

The `FT_Device` (The FTDI Devicedriver) is the final destination of the read/write data. 

**ModernRoboticsUsbDevice protocol**

All these devices are implemented in a same fashion as the original Hitechnic controllers. (no coincidence as they are manufactured by the same company:Dataport Systems inc. or some new incarnation of this company). The devices implement a memory map with registers that control certain functions of the device. The registers can be written or read by the host using a serial protocol.

**Protocol**

In the source we find:
```     
protected final byte[] writeCmd = new byte[]{(byte)85, (byte)-86, (byte)0, (byte)0, (byte)0};
protected final byte[] readCmd = new byte[]{(byte)85, (byte)-86, (byte)-128, (byte)0, (byte)0}; 
protected final byte[] respHeader = new byte[5];
```

In the constructor the length of the register map for this device is defined:

```
this.buffer = new byte[length];
this.writeCmd[4] = (byte)this.buffer.length;
this.readCmd[4] = (byte)this.buffer.length;
```

So the meaning of the command fields are:

CMD Index | value | meaning
----------|-------|--------
0 | 85 | sync byte
1 | -86 | sync byte
2 | 0 or -128 | command (0=write, -128=read)
3 | 0 | register address to read/write?
4 | n | Length of the following data write or read
5..5+n | data | The data to write (only present in write command)

The meaning of the response fields are:

RESP Index | value | meaning
----------|-------|--------
0 | 51 | sync byte
1 | -52 | sync byte
2 | ? | ?
3 | ? | register that was read/written?
4 | n | Length of data that follows
5..5+n | data | length should be equal to the requested length


***Read a register***

1. Send the `ReadCmd` bytes (5 bytes)

2. Receive the `respHeader` (5 bytes), with a maximum timeout of 100msec

3. Check the `respHeader` for validity

4. Read buffer (`length` bytes) from the device

The `respHeader` validity check is defined as follows:

```
public static boolean checkReadHeaderForSuccess(byte[] header, int expectedSize) {
        if(header.length < 5) {
            RobotLog.w("header length is too short");
            return false;
        } else if(header[0] == 51 && header[1] == -52) {
            if(TypeConversion.unsignedByteToInt(header[4]) != expectedSize) {
                RobotLog.w("header reported unexpected packet size");
                return false;
            } else {
                return true;
            }
        } else {
            RobotLog.w("header sync bytes are incorrect");
            return false;
        }
    }
```

***Write a register***

1. Send the `WriteCmd` bytes (5 bytes) 

2. Send the buffer (`Length` bytes)

3. Receive the `respHeader` (5 bytes), with a maximum timeout of 100msec

4. Check the `respHeader` for validity

**Get version number**

```
Send:     55 AA C0 83
Response: 33 CC C0 83 45 53 EA 
```

This should indicate ``Version 1.5``

**Register map**

From the classes we can reconstruct the memory map of the devices. Each device has up to 255 byte registers.


**USBLegacyController**

For the USB legacy controller we find the following registermap:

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


 
