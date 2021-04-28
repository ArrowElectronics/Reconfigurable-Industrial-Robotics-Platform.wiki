# Install Required Software

There are two (2) ways of running the demo GUI:

   1. Using an executable "app.exe" on Windows, or
   2. Using a Python script/GUI (requires initial setup)

Both methods are provided in the repository folder [MotorControlGUI](https://github.com/CriticalLink/ArrowCMR/tree/main/MotorControlGUI)

Cloning (which needs to be done once) the parent folder [ArrowCMR](https://github.com/CriticalLink/ArrowCMR) brings in the MotorControlGUI which contains the necessary software.

   - Launch a Nios II Command Shell  
   - change directory where the Motor Control demo repository can be cloned from github.

         $ cd C: (or where you want to create the folder)
         $ git clone https://github.com/CriticalLink/ArrowCMR.git 
  

# Python Setup 

An alternative to running the GUI is through a Python script. To do so, the user needs to install required tools and set up the environment.
__Note:__ This is optional and only required to run the GUI as a Python script. 

The service used for package management and code distribution in this project is Anaconda. This allows the user to recreate the python environment used for this project with ease. 

The environment pre-created for this project can be imported using Anaconda. This environment file is in the cloned repository at MotorControlGUI/Python/environment.yml.  

__Requirements:__

   - Anaconda 3 installation
   - The project file (MotorControlGUI) acquired from cloning the repository.



***

__[Run the Demonstration](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Run-the-Demonstration)__ \
__[Return to Quick Start Guide](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Servo-Drive-Demo-Quick-Start-Guide)__

<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
