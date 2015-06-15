The driver station and Robot controller use Wifi Direct (also known as Wifi P2P) to communicate.
This is a layer around the Wifi standard to establish a point to point connection between 2 or more devices using Wifi.

See for a technical background of the technology:

http://www.it.uc3m.es/pablo/papers/pdf/2012_camps_commag_wifidirect.pdf

In the FTC case, the RobotController app establishes itself as the *Group Owner* (GO) and the Driver station as a client. The Group owner basically a (WPS protected) wireless access point, and the clients connect to that access point. 

The communication is performed using UDP datagram packets on the local network, where the *Driver station* App announces its presence with 50 byte UDP Packets, sent to the x.x.x.255 broadcast address and UDP destination port 20012. The content is:

` iQSin'INDI:join|a8-06-00-c9-5c-50|Tablet`

`Tablet` is the name of the Android device, and the numbers correspond to the MAC address of the device. 

The *RobotController* App sends raw ethernet frames, with a length of ~60 or ~150 bytes. The frequency depends. If a driver station is connected ~30 packets/sec are sent, if no driver station is present ~1 packet/sec is sent.
According to the log files, the SW engineers named the protocol "RoboCol". It contains the telemetry data and robot commands.

The content of the raw Ethernet frames looks rubbish. It may be garbled or encoded using some scheme. The first 4 bytes are allways 0x00.