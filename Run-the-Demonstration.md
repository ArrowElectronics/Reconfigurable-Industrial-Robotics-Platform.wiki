# Running the Demo  

This section details the basic use of the Windows executable for the Motor Control GUI applications. It describes the steps taken to connect to a board over the serial port, starting the motor, and the options available to the user.  

There are two (2) methods of running the demo GUI:

   1. Using an executable "MotorControlGUI.exe" on Windows (preferred / simpler method)
   2. Using a Python script/GUI (more customizable / advanced method)

## Downloading the repository

Regardless of the above method used, the first step is to download the repository folder by following the steps below. This downloads an archive containing the necessary application software.

   - Click the link [ArrowCMR](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform)
   - Click the green __Code__ button and select __Download ZIP__ as shown below.
   - Unzip the downloaded __ArrowCMR-main.zip__ to your preferred location.

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/cloning_win.png" width="750" hspace="20">

- Prior to running the demo, the micro-SD Card needs to be plugged in, the board needs to be powered up and a Micro-USB cable connected between the PC and the board's USB DEBUG (J3) connector.

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/gui_connections.png" width="500" hspace="40" />

## If using the Python GUI
If using the Python GUI instead of the Windows EXE GUI, refer to the [Further Python Setup](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/GUI-Python-Script) instructions before continuing with the demonstration instructions on this page.

## Using the ADI Motor Control GUI
Regardless if you are using the Windows EXE GUI or the Python GUI, the following instructions explain the process of connecting to the platform.
- Use the provided Windows MotorControlGUI.exe to launch the Demo GUI.
   - Open a Windows Explorer window  
   - go to the unzipped repository folder ArrowCMR-main/MotorControlGUI/Executable

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig24_mot_ctrl_app.PNG" width="700" hspace="80" />  

   - double-click __MotorControlGUI.exe__ (May take a few seconds to open)

A GUI opens as shown below:

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig24_mot_ctrl_app.PNG" width="700" hspace="80" />  

### Connect to the Board   

__Note:__ In some cases the board may not be recognized as a COM port and the FTDI device driver may need to be installed. To install the driver, download the [CDM21236_Setup.zip](https://nam04.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.ftdichip.com%2FDrivers%2FCDM%2FCDM21236_Setup.zip&data=04%7C01%7Cnaji.naufel%40arrow.com%7C60427d41e6c947ec9e0c08d92697c5df%7C0beb0c359cbb4feb99e5589e415c7944%7C1%7C0%7C637583258891607992%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C0&sdata=McScohuXQTBCAGfTbd94qMLfXT4Pme8pphmykfj97rM%3D&reserved=0) and install it.

Once the application launches, the first step is to connect to the board. In the ___Serial Connection___ frame, there is a dropdown, which contains a list of all available _Serial Ports_ on the computer, and a connect button. Select the port (may take a few seconds to populate) of the board (which can be found on a Windows machine in _Device Manager_) and click __connect__. If a connection is correctly established, the connect button turns green and now displays the text `Disconnect`. You can disconnect from the board either by clicking this button or simply by closing the window.  
  

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig25_connection_ser_port.PNG" width="700" hspace="80" />  
  
<br>  
  
### Run the Motor  

__Note:__ The RPM must be set to 0 when the `Start` button is pressed.

Click __Start__ to begin motor operation with the default configuration (_Mode 1_). To change the speed, simply move the slider, or enter a specific value in the motor text field. If the motor does not rotate, ensure that you have correctly connected, and that the motor and carrier board are being powered correctly.

When you have finished using the motor, ensure that the motor is stopped before closing the program.   
  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig26_starting_the_motor.PNG" width="700" hspace="80" />  
  
<br>  
  
### Setting Motor Options  
  
<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig27_motor_options_frame.PNG" width="350" hspace="210" />  
  
<br>  
 
#### Modes  

A number of modes of motor operation are available within this application. These are predefined configuration which are sent to the motor to demonstrate the effect of a correctly tuned SINC filter. The description of these modes is as follows:  

* 	Mode 1: Closed loop FOC with optimum settings of flushing SINC filter
*	Mode 2: Open loop control with optimum settings of flushing SINC filter
*	Mode 3: Open loop control with optimum settings of continuously operating SINC filter
*	Mode 4: Open loop control with non-optimum settings of continuously operating SINC filter  

These descriptions are also available within the application by simply moving the cursor over each of the mode buttons for a short time.  

#### Plotting  

The __Enable Plot__ option interacts with the plot to toggle the plotting of SINC filter current data. Selecting this option sends a message to the motor to continuously send frames of SINC filter data to the application, which by default is plotted in scaled float format. As this option starts communication to the motor, commands to start, stop and change motor speed are disabled while this option is selected.  

__Log Data__ can be enabled while data is being plotted and continuously logs the last frame of data from the motor. Data are stored in the text file `logfile.log` residing in the same folder as the Executable file.  

__FFT__ is an option which plots the _Fast Fourier Transform_ of the motor current data. This replaces the _Current-against-time_ data and instead plots _Current-against-frequency_.  
 
The _Hold Frame_ option is used alongside the FFT plot, by saving a freeze-frame of the current FFT data. This allows the user to compare data from one mode to another. As the motor cannot update its mode while it is running the process for displaying one mode against another is as follows:  

*	Select initial desired mode (e.g. _Mode 2_)
*	Start the motor 
*	Set the motor’s speed to some value (e.g. 250 RPM)
*	Enable the motor plot
*	Press the __Hold Frame__ button to freeze-frame the current data.
*	Stop the motor plot, and then stop the motor
*	Select a new mode (e.g. _Mode 4_)
*	Start the motor and set its speed to the same value (e.g. 250 RPM)
*	Select __Enable Plot__
*	The new mode is displayed and can be compared to the freeze-frame of the previous mode
*	The __Hold Frame__ command can be used to compare any number of modes
*	Use the __Clear Frame__ command to clear all frozen frames of data

An example of the FFT with _Hold Frame_ is shown in the figure below. This plot was obtained by first running the motor in Mode 2 at 250 RPM (Frame 1 Mode 2: U, V) and second by running the motor in _Mode 4_ at 250 RPM (Phase U, Phase V). Notice how _Mode 4_ shows significant more noise ~3200Hz due to incorrect alignment of the SINC filter impulse response.  

 <img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig28_comparing_fft.PNG" width="600" hspace="80" />  
  
<br>   


#### Down Sample  

The _Down Sample_ option consists of an entry box and a submission button. The entry box takes an integer argument and updates the motor down sampling factor by this amount. This increases the sampling time for individual data points. Essentially, this multiplies the base timescale of the data (0.02 seconds) by the down sampling factor, to show data over a longer period of time. The number of data samples remains the same (200).  
 

<br>  

 
***

__[Return to Quick Start Guide](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Reconfigurable-Motion-and-Robotics-Demo-Quick-Start-Guide)__

__[Return to Build the Example Design](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Reconfigurable-Motion-and-Robotics-Demo-Platform-Build-the-Example-Design)__

<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
