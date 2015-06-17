The modern Robotics interafaces for FIRST FTC are USB connected devices.

See: http://modernroboticsinc.com/

They seem to be based on the "old" I2C connected HiTecnic devices. Instead of I2C, an USB connection is used. But the internal logic seems to be similar
1. Microcontroller inside
2. Serial Link (a FTDI USB-->SERIAL uart chip is used)
3. Register based access to servo and motor functions

VID=1027, PID=24577 