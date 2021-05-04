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


## Using Python 

An alternative way to running the GUI is using a provided Python script.

__Note:__ Before using Python, it needs to be set up properly as described in [Install Required Software](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Install-Required-Software#python-setup).  

The Python script can be run using the GUI or a command shell.

   - [Using Anaconda GUI](#using-anaconda-gui)
   - [Using Anaconda Command Shell](#using-anaconda-command-shell)

### Using Anaconda GUI

1. Open the Anaconda GUI by typing __Anaconda Navigator__ in the Windows Search bar and running it.

2. Click the ___Environments___ symbol in the left margin then click ___Import___ at the bottom of thae pane, and navigate to the __\<folder location\>/MotorControlGUI/Python/environmet.yml__ for Specification File fields, on the PC and click the Green ___Import___ button.

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/Anaconda_env.png" width="600" hspace="80" />

__Note:__ This may take a while for the first time import.

3. Click the ___Home___ symbol in the left margin and Launch the __Spyder__ Application.

4. In the Spyder App widow, click the __Open File__ icon and navigate to open the \<folder location\>/MotorControlGUI/Python/app.py file.

5. Click the ___Run___ button.

   - ___Note:___ The ADI GUI may open behind the Spyder GUI and may not be visible. Look for it.

### Using Anaconda Command Shell

1. Open the Anaconda command shell by typing _Anaconda Prompt_ in the Windows Search bar.    

1. If the project environment has not been previously established, import the pre-created one using:   
   `$ conda create -n motorGUI_env -f \<folder location\>/MotorControlGUI/Python/environment.yml`

1. Activate the environment:   
   `$ conda activate motorGUI_env`
  
1. Run the application using the commands:   
```
     $ cd \<folder location\>/MotorControlGUI/Python
     $ python app.py   
```

If you want to look at the source code, in the anaconda-supported IDE of your choice (Spyder is recommended for this project), open the _app.py_ file in the _MotorControlGUI_ folder. If you need to install an _IDE_, use the following command, and hit `[y]` on the keyboard when prompted:  
  
        $ conda install spyder  

You can then run this IDE in the current environment from the anaconda prompt by typing:  
  
        $ spyder \<folder location\>/MotorControlGUI/Python/app.py  

Then go to step 5 of "Using Anaconda GUI".


## Using the GUI

In any of the chosen methods, a GUI opens as shown below:

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig24_mot_ctrl_app.PNG" width="700" hspace="80" />  

### Connect to the Board   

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

__Log Data__ can be enabled while data is being plotted and continuously logs the last frame of data from the motor. Data are stored in the text file `logfile.txt`.  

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

__[Run the Demonstration](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Run-the-Demonstration)__ \
__[Return to Quick Start Guide](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Servo-Drive-Demo-Quick-Start-Guide)__

<br>  

<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
