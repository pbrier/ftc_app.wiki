The driver station and Robot controller use Wifi Direct (also known as Wifi P2P) to communicate.
This is a layer around the Wifi standard to establish a point to point connection between 2 or more devices using Wifi.

See for a technical background of the technology:

http://www.it.uc3m.es/pablo/papers/pdf/2012_camps_commag_wifidirect.pdf

In the FTC case, the RobotController app establishes itself as the *Group Owner* (GO) and the Driver station as a client. The Group owner basically a (WPS protected) wireless access point, and the clients connect to that access point. 

The communication is performed using UDP datagram packets on the local network.

According to the log files, the SW engineers named the protocol "RoboCol"

