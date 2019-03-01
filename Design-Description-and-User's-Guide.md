## Project Setup

### **Hardware**

While the MPU6050 can be interfaced either with a Raspberry Pi or Arduino Microcontroller, Raspberry Pi was chosen for this implementation. The model used was a Raspberry Pi 3 B+ and a model of the setup between the Microcontroller and MPU6050 Chip as well as a list of components are shown below. The only difference between the physical setup and the model being the use of a breadboard to hold the MPU6050 Chip.


<p align="center">
<img src="https://github.com/RossC3/ECE387_Midterm/blob/master/MPU6050%20Interfacing%20with%20Raspberry%20Pi.png">
</p>

<p align="center">
<b>MPU 6050 Module Interfacing with Raspberry Pi 3 B+</b>
</p>

Components
* Raspberry Pi B+
* Breadboard
* Male to Female Jumper Wires (1 Red, 1 Black, 1 Orange, and 1 Blue)
* MPU 6050 Module


### **Software**

The language of choice for this project was Python due to its small learning curve and ease of use with the MPU 6050 Chip. To use the various functions of the MPU 6050 various modules were created as part of a library. All of the modules within the repository can be used individually, but they have been optimized so that a user not import all of them into his or her script to accomplish their tasks.

**Setup.py**

This script was modified from a script found at [Electronic Wings](http://www.electronicwings.com/raspberry-pi/mpu6050-accelerometergyroscope-interfacing-with-raspberry-pi).

Setup.py allocates register space, initializes the necessary pins on the Raspberry Pi and processes all the data from the MPU 6050 module formatting it into useable outputs. The gyroscopic data is converted to degrees per second and the Accelerometer is converted to g's. This module is not meant to be directly interfaced with by the user but is implemented by other modules within the library, but does contain get Methods for all 6 axis values incase a desired implementation calls for it.


**Calculations.py**

Calculations.py imports data from Setup.py and handles calibration of the gyroscope to account for errors in measurements due to physical position of the chip. The calibration function works by collecting one thousand samples of rotations on each of the axes at rest calculated from the acceleration data and finding the average value. These calibrations are then used to correct the error in rotation by normalizing the calculated rotation by the average calculated.

Calculations.py can be used by other scripts to give the +/- rotation away from zero on both the X and Y axis and also has get methods for each axis' acceleration value converted from g's to meters per second for ease of use.

**TiltControls.py**

TiltControls.py imports data from Calculations.py in order to create methods that output whether the MPU 6050 chip is tilting and on what access it is. When implemented in another script, the orientation of the chip has to be set by the user in order to determine the primary horizontal axis. The methods within the module, e.g. Right() return a boolean in order to tell the user if the chip is tilting to the right or not. The user must also set the tilt sensitivity of the controller. For example, the controls for the demo game included in this wiki are extremely sensitive with the Right() method returning true if the degree of rotation exceeds 1 degree. However in another implementation, such as one focused on monitoring balance, the threshold before Right() returned true would be greatly increased. The idea behind this script was that for many applications like balancing or controlling objects, it would be the only module necessary for the user to use.

  

