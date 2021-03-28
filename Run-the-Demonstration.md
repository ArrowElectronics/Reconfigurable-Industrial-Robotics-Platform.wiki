## Running the Demo  

This section details the basic use of the Python Motor Control GUI application. It describes the steps taken to connect to a board over the serial port, starting the motor, and the options available to the user.  

### Launching The GUI  

There are two options available to the user to run this application. There is the basic python script, which requires additional setup, described in the _Python Setup_ section. The the preferred and simpler option is to run the executable (app.exe), which has been designed to run on a Windows machine.   

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig24_mot_ctrl_app.PNG" width="600" hspace="80" />  
  
### Connecting to the Board   

Once the application launches, the first step is to connect to the board. In the connect frame, there is a dropdown, which contains a list of all available _Serial Ports_ on the computer, and a connect button. Select the port of the board (which can be found on a Windows machine in _Device Manager_) and click __connect__. If a connection is correctly established, the connect button turns green and now displays the text `Disconnect`. You can disconnect from the board either by clicking this button or simply by closing the window.  
  

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/fig25_connection_ser_port.PNG" width="700" hspace="80" />  
  
<br>  
  
### Running the Motor  

Once connected, the motor can be controlled via the _Motor Control_ frame. Click __Start__ to begin motor operation with the default configuration (_Mode 1_). The motor speed is set to `0 RPM` each time it is started. To change the speed, simply move the slider, or enter a specific value in the motor text field. If the motor does not rotate, ensure that you have correctly connected, and that the motor and carrier board are being powered correctly.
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
 
### Python Setup  

An alternative to running the GUI as an executable is to run it as a Python script. To do so the user need to install required tools and set up the environment. Note, this is optional and only required to run the GUI as a Python script.  

The service used for package management and code distribution in this project is Anaconda. This allows for the user to recreate the python environment used for this project with ease. The environment created for this project can be imported using Anaconda and a _.yml_ file. If you wish to create an environment from scratch to run the project yourself, simply consult the _requirements.txt_ file in the _MotorControlGUI_ folder, which lists all the python modules requires to run the project.  
 
Requirements:  
*	Anaconda 3 
*	The project file (MotorControlGUI)   


1. Open _Anaconda Navigator_ by typing its name in the Windows Search bar.

1. Click the ___Environments___ symbol in the left margin and navigate to the __MotorControlGUI/Python/environmet.yml__ for Specificatio File fiels, on the PC and click ___Import___.

<img src="https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/blob/main/images/Anaconda_env.png" width="600" hspace="80" />

__Note:__ This may take a while for the first time import.

1. Click the ___Home___ symbol in the left margin and Launch the __Spyder__ Application.

1. In the Spyder App widow, open the MotorControlGUI/Python/app.py file.

1. Click the ___Run___ button.

## Recreating the Python environment

In order to recreate the environment used for the project, simply download the _MotorControlGUI_ folder. Take note of the folder into which you download this file. Within the _MotorControlGUI_ folder, there should be a file called “environment.yml”. Once you have installed Anaconda, open your anaconda navigator by typing _anaconda navigator_ into the search bar. This opens a command prompt.  
  
To create the anaconda environment:   
  
        $ conda env create -f Your/Path/Here/MotorControlGUI/environment.yml  
  


Where _Your/Path/Here_ indicates the directories in which _MotorControlGUI_ was downloaded.  
  
For example  
  
        $ C:/Software/MotorControlGUI/environment.yml  

  
This creates a new anaconda environment. To see if it has been successfully created, use the command:  
 
        $ conda env list  

This prints all available anaconda directories, with a (*) symbol next to the active environment. By default, this is the base environment. Activate your new environment with the command:   

        $ conda activate motorGUI_env  

You are now ready to launch the project. If you simply want to run the application, use the following commands.  
  
        $ python Your/Path/Here/MotorControlGUI/app.py  

If you want to look at the source code, in the anaconda-supported IDE of your choice (Spyder is recommended for this project), open the _app.py_ file in the _MotorControlGUI_ folder. If you need to install an _IDE_, use the following command, and hit `[y]` on the keyboard when prompted:  
  
        $ conda install spyder  

You can then run this IDE in the current environment from the anaconda prompt by typing:  
  
        $ spyder Your/Path/Here/MotorControlGUI/app.py  


<br>  

 
***

__[Return to Quick Start Guide](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Servo-Drive-Demo-Quick-Start-Guide)__