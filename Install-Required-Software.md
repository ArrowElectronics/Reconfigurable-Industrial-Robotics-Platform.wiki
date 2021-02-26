What needs to be installed. Exe version or interpretive version

Python Setup 

An alternative to running the GUI as an executable is to run it as a Python script. To do so the user need to install required tools and set up the environment. Note, this is optional and only required to run the GUI as a Python script. 

The service used for package management and code distribution in this project is Anaconda. This allows for the user to recreate the python environment used for this project with ease. The environment created for this project can be imported using Anaconda and a .yml file. If you wish to create an environment from scratch to run the project yourself, simply consult the “requirements.txt” file in the MotorControlGUI folder, which lists all the python modules requires to run the project.  

Requirements: 

Anaconda 3  

The project file (MotorControlGUI)  

In order to recreate the environment used for the project, simply download the MotorControlGUI folder. Take note of the folder into which you download this file. Within the MotorControlGUI folder, there should be a file called “environment.yml”. Once you have installed Anaconda, open your anaconda navigator by typing “anaconda navigator” into the search bar. This opens a command prompt. To create the anaconda environment: 

“conda env create -f Your/Path/Here/MotorControlGUI/environment.yml” 

Where Your/Path/Here indicates the directories in which MotorControlGUI was downloaded. For example 

C:/Software/MotorControlGUI/environment.yml 

This creates a new anaconda environment. To see if it has been successfully created, use the command:  

“conda env list”  

This prints all available anaconda directories, with a (*) symbol next to the active environment. By default, this is the base environment. Activate your new environment with the command:  

“conda activate motorGUI_env”  

You are now ready to launch the project. If you simply want to run the application, use the following commands. 

“python Your/Path/Here/MotorControlGUI/app.py” 

 

If you want to look at the source code, in the anaconda-supported IDE of your choice (Spyder is recommended for this project), open the “app.py” file in the MotorControlGUI folder. If you need to install an IDE, use the following command, and hit [y] on the keyboard when prompted: 

“conda install spyder” 

You can then run this IDE in the current environment from the anaconda prompt by typing: 

“spyder Your/Path/Here/MotorControlGUI/app.py” 

***

__[Run the Demonstration](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Run-the-Demonstration)__ \
__[Return to Quick Start Guide](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Servo-Drive-Demo-Quick-Start-Guide)__

