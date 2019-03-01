### Objective

The goal of this project was to create a library out of python modules that could be used to interact with a gyroscope and accelerometer. Documentation of the setup process and basic tutorials for use were also included for easy use of similar chips. A demo of the device's application as a controller was also created and recorded.

### Background Information
**Gyroscope**

Gyroscopes are sensors that measure angular velocity or the velocity at which something is spinning about a given axis. The three axes of rotation are x, y, and z. The angular velocity output by the gyroscope is measured in degrees per second or rotations per minute. Unlike accelerometers, gyroscopes are unaffected by gravity. While accelerometers can be used to easily calculate pitch (x) and roll (y), a gyroscope must be used to calculate yaw (z).

Common Applications:

* SmartPhones
* Space Navigation
* Missile Control
* etc 



**Accelerometer**

Accelerometers are sensors that can be used to sense static and dynamic acceleration. Examples of these are gravity and quick movements, respectively. Because of its ability to sense gravitational acceleration, an accelerometer is can be used to calculate angular rotation in the x and y axes. Because of this, accelerometers are often used as tilt sensors. Accelerometers can also be used as motion sensors from which velocity of movement can be calculated and they can detect freefall.

Common Applications:

* Motion Controllers: Nintendo Switch, Playstation VR, etc...
* Smart Phones
* Device Protection


**MPU6050**

The chip chosen for this project was the MPU6050 sensor. The MPU6050 can sense motion on 6-axes with its 3-axis Accelerometor and 3 Axis Gyroscope. There is also a built in Digital Motion Processor for reading motion data and a Temperature sensor that can be used to calculate Drift in certain applications.

<p align="center">
<img src="https://github.com/RossC3/ECE387_Midterm/blob/master/MPU6050.png">
</p>

<p align="center">
MPU 6050 Module Courtesy of Fritzing
</p>

Important Pins

* VCC: 5V DC Power Supply Pin
* GND: Ground Pin
* SDA: Serial Data Pin
* SCL: Serial Clock Pin
* XDA: Serial Data Pin pass through for other I2C devices
* XCL: Serial Clock Pin pass through for other I2C devices
