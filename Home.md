Welcome to the Pixy2LabVIEW wiki!

Pixy2LabVIEW now supports FIRST Robotics Competition LabVIEW teams!

# Getting Started with FRC Version
## Prerequisites
You'll need to install 2019 FRC Software from National Instruments: http://www.ni.com/download/labview-for-frc-18.0/7841/en/

And the FRC 2019 Update Suite: http://www.ni.com/download/first-robotics-software-2017/7904/en/

A great installation guide can be found here: https://wpilib.screenstepslive.com/s/currentCS/m/labview/l/1027501-installing-labview-for-frc-2019-labview-only

You'll also need to install VI Package Manager: https://vipm.jki.net/

## Installation

Download the FRC installer located here: https://github.com/charmedlabs/Pixy2LabVIEW/tree/master/installer

Double-clicking it will open VI Package Manager. Click 'Install':
![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Installation/VIPM.PNG)

Once installation is successful, you'll see:
![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Installation/VIPM3.PNG)

Click Finish to complete the installation.

## Connecting Pixy2 to roboRIO
First, configure Pixy2 to use the SPI interface. Using PixyMon2, configure Pixy2 for SPI Slave Select communication:

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Wiring/ConfigureDialogSPI.png)

Connect Pixy and roboRIO using the supplied cable:

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Wiring/FRC%20Cable.png)

Notice that you need to connect the cable as shown with the "Pixy2 End" connected to Pixy2 and the other connected to roboRIO.

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Wiring/FRC%20Cable%20Closeup.PNG)

Connecting to Pixy2 can be accomplished in several other ways. See:
https://github.com/charmedlabs/Pixy2LabVIEW/wiki/Other-Ways-to-Connect-Pixy2

## Quick Start Project
We've provided a quickstart project to get you up and running. Find it here:
https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/test/FRC/FRC%20Quickstart.lvproj

Open LabVIEW FRC and then open a project by selecting Browse...
Browse to the Quickstart project and open it.

Select the roboRIO, right-click, then click connect.

You can now download and run each VI by double-clicking the VI you want to run then clicking the run button. This will download and run the VI on roboRIO and display the output on the PC.

Two examples are provided. One that runs color connected components and a second that runs line following mode. Remember that you need to train Pixy2 the color you want to track in CCC mode.

## Next Steps
Explore the palettes: https://github.com/charmedlabs/Pixy2LabVIEW/wiki/Palettes

Build a robot to follow lines, chase a colored ball, and more...

Questions? Comments? Need help?
Contact us on our forums!
https://forum.pixycam.com/