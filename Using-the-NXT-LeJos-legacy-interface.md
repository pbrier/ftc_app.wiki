In order to use the NXT as a legacy interface, yoy have to flash it with the Lejos firmware and Android communication program.

Perform the following steps:

1. Download and install [LeJos](http://www.lejos.org/nxj.php) on your computer. You can find the installer for windows [Here](http://sourceforge.net/projects/nxt.lejos.p/files/0.9.1beta-3/leJOS_NXJ_0.9.1beta-3_win32_setup.exe/download).

2. Flash your NXT brick with the new firmware. The installation instructions for windows can be found [Here on the LeJos Site](http://www.lejos.org/nxt/nxj/tutorial/Preliminaries/GettingStartedWindows.htm)

3. If your NXT brick starts with Lejos, you have to upload the Android Communication program to the brick. The compiled version of this program can be found [Here: NxtControllerApp.nxj](https://github.com/pbrier/ftc_app/blob/private-pbrier/ftc_nxt/NxtControllerApp.nxj?raw=true). You can use the `nxjupload` command as described in the [LeJos tutorials](http://www.lejos.org/nxt/nxj/tutorial/Preliminaries/FirstProgram.htm) on the command line using this command:

```nxjupload NtxControllerApp.nxj```

If you want to further develop the NxtControllerApp you can use the [Eclipse Java IDE](http://www.eclipse.org/downloads/)  with the [Lejos Plugin](http://www.lejos.org/nxt/nxj/tutorial/Preliminaries/UsingEclipse.htm)

Now you are ready to use the program:

1. Make sure you have the correct version of the ftc_app installed on your phone from [This github repo](https://github.com/pbrier/ftc_app/tree/private-pbrier) (make sure you get the ```private-pbrier``` branch).

1. Start the NxtControllerApp using the file menu on the NXT. It should say ```Waiting for Android``` on the LCD

2. Connect the NXT to you Android phone using an OTG cable. It should automatically ask you to start the ***FTC Robot Controller App***

3. Once the app is started and connected to your driver station, select the ```pbrier``` opmode and start driving.
