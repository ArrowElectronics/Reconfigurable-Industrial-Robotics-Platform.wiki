# Encoder IF for the FPGA  

## Features of the QEP (Quadrature Encoder Pulse)  

The QEP IP in the Intel Cyclone V FPGA has the following features:

* Quadrature encoder for 2-bit grey code​
* Position capture by index pulse​
* Minimum pulse filter on all input signals​
* Clock-domain synchronization on all input signals​
* Synchronization to PWM possible​
* Position measurement​
  * With and without synchronization to external trigger​
* N-by-1 speed measurement​
  * With and without synchronization to external trigger​
* N-by-N speed measurement​
  * With and without synchronization to external trigger​
* Configurable clockwise/counter-clockwise rotation​
* Configurable position roll-over​
* Position direction detection​
  
## QEP Implementation  

Incremental encoders continue to be a very popular position sensor​.  The purpose of this block is to decode a 2-bit grey code from an incremental encoder into a rotor position and speed measurement​.  The block also acts as an interface for 3 hall elements (absolute position).  
  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/qep_ip.png" width="600" hspace="30">  
  
<br>  
​
  
<br><br>  

__[Back to FPGA Architecture home](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Servo-Drive-Platform-FPGA-Architecture)__ 