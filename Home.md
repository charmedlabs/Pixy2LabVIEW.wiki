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

## Palette
The FRC Pixy2 palette can be found in the Third Party palette of the WPI Robotics Library which installs with the 2019 update.

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Installation/Palette.png)

Give it a try!

# Version Info
### 1.0.0.1
* Initial release.
* I2C support only.

### 1.0.0.2
* SPI support added.

### 1.0.0.3
* UART support added

### 1.0.0.4
* additional APIs added - line tracking, get RGB, set camera brightness

### 1.0.0.5
* fixed palette

Questions? Comments? Need help?
Contact us on our forums!
https://forum.pixycam.com/