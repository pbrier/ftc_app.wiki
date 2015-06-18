In order to debug a device remotely via Wifi, you can instruct the android device adb server to listen to an TCP/IP socket. According to

http://stackoverflow.com/questions/2604727/how-can-i-connect-to-android-with-adb-over-tcp

Open a terminal on the android device (`ALT+F1` for android X86):

```
su
setprop service.adb.tcp.port 5555
stop adbd
start adbd
```

Now het the IP address from your android device (you can also look on the Wifi-->More-->Advanced screen on the phone)

```
netcfg
```

And use it on your PC to connect with the following command (assuming the IP was 192.168.2.20):

```
 ./adb connect 192.168.2.20:5555
```

# Note: problems starting Android Studio

I have found android studio ***to Hang*** on startup (completely unresponsive to mouse and keyboard) when the connected device is no longer available. The the following command:

```
adb disconnect
```

to get things going again.

# Command directly from PC

If you already have a USB ADB connection to the device, you can also type the following command on the PC:

```
adb tcpip 5555
adb connect 192.168.0.101:5555
```
Now you are working via Wifi (assuming your IP is 192.168.0.101, change to your actual device IP number)

