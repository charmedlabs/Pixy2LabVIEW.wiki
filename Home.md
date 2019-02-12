Welcome to the Pixy2LabVIEW wiki!

Pixy2LabVIEW now supports FIRST Robotics Competition LabVIEW teams!

# Getting Started with FRC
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
You have several options on how to physically connect Pixy2 to roboRIO. Pixy2LabVIEW supports three interfaces on roboRIO: I2C, SPI and UART. On roboRIO, there are a couple of options for both I2C and SPI, giving you five different ways to connect Pixy2 to roboRIO.

### I2C
You have two options to connect Pixy2 to roboRIO via I2C. You can use the I2C connector or the MXP connector.

First, using PixyMon2, configure Pixy2 for I2C communication:

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Wiring/ConfigureDialogI2C.png)

Select I2C from the "Data out port" and an available I2C address. (The default is 0x54.)

To use the I2C connector, connect Pixy2 as shown:
![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Wiring/I2C1.PNG)

* Pixy 5V (2) --> roboRIO DIO 5V (you have several pin options shown is DIO 0 5V)
* Pixy GND (6) --> roboRIO I2C GND
* Pixy I2C SCK (3) --> roboRIO I2C SCL
* Pixy I2C SDA (9) --> roboRIO I2C SDA

In LabVIEW, use the Init I2C VI and use "I2C On-Board" bus and select the same I2C address that you used in the Pixy2 Configuration dialog above.

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Wiring/I2C_LV1.PNG)

To use the MXP connector, connect Pixy2 as shown:
![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Wiring/I2C2.PNG)

* Pixy 5V (2) --> roboRIO MXP 5V (1)
* Pixy GND (6) --> roboRIO MXP DGND  (you have several pin options shown is DGND 12)
* Pixy I2C SCK (3) --> roboRIO MXP SCL (32)
* Pixy I2C SDA (9) --> roboRIO MXP SDA (34)

In LabVIEW, use the Init I2C VI and use "I2C MXP" bus and select the same I2C address that you used in the Pixy2 Configuration dialog above.

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Wiring/I2C_LV2.PNG)

### SPI
You have two options to connect Pixy2 to roboRIO via SPI. You can use the SPI connector or the MXP connector.

First, using PixyMon2, configure Pixy2 for SPI Slave Select communication:

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Wiring/ConfigureDialogSPI.png)

To use the SPI connector, connect Pixy2 as shown:

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Wiring/SPI1.PNG)

* Pixy 5V (2) --> roboRIO SPI 5V
* Pixy GND (6) --> roboRIO SPI GND
* Pixy SPI MOSI (4) --> roboRIO SPI MOSI
* Pixy SPI MISO (1) --> roboRIO SPI MISO
* Pixy SPI SCK (3) --> roboRIO SPI SCLK
* Pixy SPI SS (7) --> roboRIO SPI CS0 (you have several pin options shown is CS0. Be sure the pin you wire matches your SPI initialization choice in LabVIEW!)

In LabVIEW, use the Init SPI VI and use "SPI On-Board, CSx" bus. You have four choices here. Just be sure to select the correct slave select index (CS0, CS1, CS2, CS3) as the one you wired to roboRIO.

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Wiring/SPI_LV1.png)

To use the MXP connector, connect Pixy2 as shown:
![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Wiring/SPI2.PNG)

* Pixy 5V (2) --> roboRIO MXP 5V (1)
* Pixy GND (6) --> roboRIO MXP DGND (you have several pin options shown is DGND 16)
* Pixy SPI MOSI (4) --> roboRIO MXP MOSI (25)
* Pixy SPI MISO (1) --> roboRIO MXP MISO (23)
* Pixy SPI SCK (3) --> roboRIO MXP SPI CLK (21)
* Pixy SPI SS (7) --> roboRIO MXP SPICS (19)

In LabVIEW, use the Init SPI VI and use "SPI MXP" bus:

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Wiring/SPI_LV2.png)

### UART
You have only one choice when using Pixy connected directly to roboRIO via UART. That is to use the MXP connector. Connect Pixy2 as shown:
![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Wiring/UART.PNG)

* Pixy 5V (2) --> roboRIO MXP 5V (1)
* Pixy GND (6) --> roboRIO MXP DGND  (you have several pin options shown is DGND 8)
* Pixy UART Tx (4) --> roboRIO MXP UART.RX (10)
* Pixy UART Rx (1) --> roboRIO MXP UART.TX (14)

In LabVIEW, use the Init UART VI and use "MXP TTL" serial port.

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Wiring/UART_LV.PNG)

Do not attempt to connect Pixy2 directly to the RS-232 port on roboRIO. The voltage levels are incompatible. You will need a RS-232 to TTL converter to use this port. By default the Pixy2 LabVIEW software does not support RS-232 mode, but you can easily enable it by looking at the block diagram of the UART Init VI and removing the case structure that throws the error.

## Examples
Use the example finder to locate Pixy2 example VIs.

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Installation/FindExamples1.PNG)

Search for "Pixy" to find all Pixy2 example VIs.

![](https://github.com/charmedlabs/Pixy2LabVIEW/blob/master/documentation/FRC/Installation/FindExamples2.PNG)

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