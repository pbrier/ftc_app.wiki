It is possible to run the RobotController in the android emulator. However: you have no connection to the DriverStation or to the actual hardware.

We are studying scenarios that would allow easy development. Different scenarios are imaginable, for different use-cases, ranging from full simulation to real robot:

1. Simulated DriverStation and RobotController on a PC

2. Simulated DS and RC on a PC, where the DS is connected to real joysticks

3. Simulated DS and RC on a PC, with real joysticks and connected to real robot (via USB)

4. Simulated DS on PC, real robot connect to android device 

Currently the WifiDirect communication an closed source nature of the FTC SDK prevents the actual implementation. However that might change.

For scenario *1* there is a start of a solution [here](https://github.com/levydev/ftc_app) this implements a simulated hardware layer. This allows development without a driverstation and without actual HW.

