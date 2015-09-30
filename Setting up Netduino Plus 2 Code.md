## Initial Setup ##

Go to [http://netduino.com/downloads/](http://netduino.com/downloads/) and download and install the three components of the Netduino Plus 2 development environment.

For information on how to set up a new project, please refer to the [getting started guide](http://netduino.com/downloads/gettingstarted.pdf).

## Running the Existing Code ##

To run the existing Netduino Plus 2 code with the python application, you will first need to configure your network interface.

In Control Panel\Network and Internet\Network Connections, right-click your ethernet conection and select "Properties" from the dropdown menu.  Select IPv4 and press the Properties button.  In the dialog that appears, select a static IP of 10.0.0.31 with a subnet mask of 255.255.255.0, leaving all other settings blank.  Click apply.

![Settings should look like this.](http://i.imgur.com/3C3nZiy.png)

Connect the Netduino Plus 2 with the USB and ethernet cable.

Open the NetduinoSolenoidControl project in Visual Studio, compile it, and hit "Debug" to download and run the control code.