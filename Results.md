### Demos

* **Controller Demo**: https://www.youtube.com/watch?v=A08UE4ftl3k
* **Tilt Demo**: https://www.youtube.com/watch?v=pn2xJc4xEqE

### Presentation of Results

Using this implementation of the MPU 6050 Gyroscope and Accelerometer, I have created a library of python modules that can interact with the data from the module for a variety of uses. As an application of this library, I have successfully controlled objects based on the tilt and degree of tilt of the sensor and measured balance based on the degree of tilt.

**Challenges**

Challenges Faced include:

* Lack of Experience with Python and Raspberry Pi
* Complexity in measuring rotation from 0 on the Z axis. While this can be accomplished on the X and Y axes with trigonometry, this same solution does not apply for the rotation on the Z
* Optimizing library for ease of user experience as well as for multiple implementations

**Improvements**

Since the purpose of this project was to build a basic library for chip use the implementation and design of the hardware and software could definitely be improved.

Some improvements include:

* Creating a GUI for rotation and acceleration measurement
* Improving the scripts to not only measure the rotation from zero on the X and Y axes, but also on the Z 
* Adding more modules to the library that can be used for different implementations outside of simple controls and measuring tilt. Ideas include calculating the force of a movement based on acceleration and measuring velocity.
* Testing applicability of library to other similar sensors.
* Better optimization and encapsulation of scripts for easier use

**Learnings**

* Better understanding of memory and space allocation of processor
* Basic Python programming skills and use of Object Oriented Programming
* Knowledge of how gyroscopes and accelerometers, uses and functions
* Understanding about how code libraries can be created and implemented


### Conclusion

Basic creation of a library for a gyroscope and accelerometer module was, in my mind, successful. The goal of creating an easy to use library for multiple implementations of the sensor was met. However, improvements can still be made to the optimization of the library and more scripts could be created to meet all necessary applications of the MPU 6050 and similar sensors.



