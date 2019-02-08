Welcome! You've found Pixy2 LabVIEW support for the FIRST Robotics Competition!

# Getting Started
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

Click Finish

You should now see an option to _Show in Palettes_ or _Show Examples_.
![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Installation/VIPM4.PNG)

## Examples
Clicking _Show Examples_ will open the folder containing Pixy2 example VIs.

The first two examples are for Color Connected Components and Line Tracking. The CCC example will open the I2C interface, request Pixy2 to return connected components then plot them on a simple picture control.

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Installation/CCC_Ex.PNG)

The Line Tracking example will open the I2C interface, request Pixy2 to return lines and intersections then plot them on a simple picture control.

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Installation/LineTrack_Ex.PNG)

Remember, these examples won't run unless you've created a NI roboRIO project. This can be done from the FRC 2019 Getting Started page by clicking on FRC roboRIO Project and following the prompts.

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Installation/FRC_RoboRIO_Project.png)

## Palette
The FRC Pixy2 palette can be found in the Third Party palette of the WPI Robotics Library which installs with the 2019 update.

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Installation/Palette.png)

Give it a try!

# Version Info
### 1.0.0.1
* Initial release.
* I2C support only.


Questions? Comments? Need help?
Contact us on our forums!
https://forum.pixycam.com/