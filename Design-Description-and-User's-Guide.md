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

Functions include:

* **MPU_Init**: Writes data from MPU 6050 to registers allocated to it at run time.
* **read_raw_data**: Reads data from the MPU 6050 device based on the address of the component given
* **getGx**: returns X angular velocity in degrees per second
* **getGy**: returns Y angular velocity in degrees per second
* **getGz**: returns Z angular velocity in degrees per second
* **getAx**: returns X acceleration in G-Force (g)
* **getAy**: returns Y acceleration in G-Force (g)
* **getAz**: returns Z acceleration in G-Force (g)


**Calculations.py**

Calculations.py imports data from Setup.py and handles calibration of the gyroscope to account for errors in measurements due to physical position of the chip. The calibration function works by collecting one thousand samples of rotations on each of the axes at rest calculated from the acceleration data and finding the average value. These calibrations are then used to correct the error in rotation by normalizing the calculated rotation by the average calculated.

Calculations.py can be used by other scripts to give the +/- rotation away from zero on both the X and Y axis and also has get methods for each axis' acceleration value converted from g's to meters per second for ease of use.

Functions include:

* **dist**: calculates the distance between two points or values on the  xyz axes
* **getYRotation**: Outputs +/- Y rotation from approximately zero based on calibration
* **getXRotation**: Outputs +/- X rotation from approximately zero based on calibration
* **getZRotation**: Similar to other functions, but is not consistent 100% of the time. Needs further reworking and connection to magnometer to get correct measurements
* **getXAcceleration**: Returns X acceleration component in m/s
* **getYAcceleration**: Returns Y acceleration component in m/s
* **getZAcceleration**: Returns Z acceleration component in m/s
* **getXG**: Returns X angular velocity in degrees per second
* **getYG**: Returns Y angular velocity in degrees per second
* **getZG**: Returns Z angular velocity in degrees per second
* **resultantForce**: Calculates Magnitude of Resultant Force based on acceleration on all 3 axes and a given mass
* **calibrate**: Helper method that calls calX() and calY()
* **calY**: takes a sample of 100 Y rotation values at rest and calculates the average resting angular position on the Y axis
* **calX**: takes a sample of 100 X rotation values at rest and calculates the average resting angular position on the X axis


**TiltControls.py**

TiltControls.py imports data from Calculations.py in order to create methods that output whether the MPU 6050 chip is tilting and on what access it is. When implemented in another script, the orientation of the chip has to be set by the user in order to determine the primary horizontal axis. The methods within the module, e.g. Right() return a boolean in order to tell the user if the chip is tilting to the right or not. The user must also set the tilt sensitivity of the controller. For example, the controls for the demo game included in this wiki are extremely sensitive with the Right() method returning true if the degree of rotation exceeds 1 degree. However in another implementation, such as one focused on monitoring balance, the threshold before Right() returned true would be greatly increased. The idea behind this script was that for many applications like balancing or controlling objects, it would be the only module necessary for the user to use.

Functions include:

* **setOrientation**: Defines whether the X or Y axis is the vertica axis of the Controller with input 0 for Y and 1 for X. The default setting is Y.
* **setSensitivity**: Defines the degrees of sensitivity before Right, Up, Down, and Left methods return True for tilt in their respective directions. Increasing the inputs decreases sensitivity to Tilt.
* **Right**: Detects if the controllers tilt is past the +horizontal degree sensitivity
* **Left**: Detects if the controllers tilt is past the -horizontal degree sensitivity
* **Up**: Detects if the controllers tilt is past the +vertical degree sensitivity
* **Down**: Detects if the controllers tilt is past the -vertical degree sensitivity



### **Software Implementation**

This library is designed for ease of use of the programmer, specifically with those who have little python experience in mind. The most complex code to understand is located in Setup.py, which handles reading and writing from the MPU 6050 module. Keeping this in mind, the library was created so that Setup.py never be called by the user, with it being imported by Calculations.py in order to use the data from the gyroscope and accelerometer. Similarly, for many applications just being able to set the sensitivity of the tilt as well as the orientation of the chip is enough to use the MPU 6050 as a controller so TiltControls.py was created. This program uses the more complex functions and calculations of Calculations.py to create a simple controller out of the MPU 6050 module. The flow chart below shows the recommended implementation of the library.


<p align="center">
<img src="https://github.com/RossC3/ECE387_Midterm/blob/master/Implementation%20Flow%20Chart.jpg">
</p>

<p align="center">
<b>Library Implementation Flow Chart</b>
</p>  


### **Tips and Tricks**
* **Importing Scripts**: If you would like to use functions in another python script simply type **import._ScriptName_** at the top of your script. This will run the imported script so you can use its methods or calculated values.

```Python
import Calculations
...
Calculations.getYRotation()
```
* **Using TiltControls Script**: When the TiltControls Script is imported the orientation and sensitivity of your controller is preset. However, it is recommended that you manually set these parameters so you as a user are aware of these settings and so they can be easily adjusted later. Remember for orientation that 0 means the Y axis is vertical and 1 means the X-axis is vertical in your design.
```Python
TiltControls.setOrientation(1) #X is vertical
TiltControls.setSensitivity(1,1) #Movement at +/- 1 degree
```
* **Using Setup.py**: Setup.py is designed to never have to be directly accessed by the user. It is highly recommended that you do not change the code within Setup.py as it is crucial for reading the data from the sensor in a useable form. Changing registers for memory allocation can work, but could easily make the code unusable if not planned properly.

* **Interfacing with MPU 6050**: To connect the module to the necessary GPIO ports on the Raspberry Pi, the wires must either be soldered to the MPU 6050 or pins must be soldered to the module. Also, when connecting the module to your microcontroller make sure your Pi is disconnected from its power source. This can lead to a short that can make your Raspberry Pi unusable.