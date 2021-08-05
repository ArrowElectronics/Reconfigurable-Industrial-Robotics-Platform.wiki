# Python Setup 

An alternative to running the Windows EXE GUI is through a Python script, which can also run on Windows. This requires installing the following tools and setting up the environment.
__Note:__ This is optional and only required to run the GUI as a Python script. 

The service used for package management and code distribution in this project is Anaconda. This allows the user to recreate the python environment used for this project with ease. 

The environment pre-created for this project can be imported using Anaconda. This environment file is in the cloned repository at MotorControlGUI/Python/environment.yml.  

__Requirements:__

   - Download and install [Anaconda 3](https://www.anaconda.com/products/individual)
   - The project file (MotorControlGUI) acquired from cloning the repository.

The Python script can be run using one of either method:

   - Using Anaconda Navigator
   - Using Anaconda Command Shell

### Using Anaconda Navigator

1. Open Anaconda Navigator by typing __Anaconda Navigator__ in the Windows Search bar and running it.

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

Then go to step 5 of [Using Anaconda GUI](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/GUI-Python-Script/#using-anaconda-gui).


## Using the ADI Motor Control GUI application

The Python GUI operates very similarly to the Windows GUI. Either method provides a GUI to interface to the platform. Further instructions are described in the demonstration section.

__[Return to Run the Demonstration](https://github.com/ArrowElectronics/Reconfigurable-Industrial-Robotics-Platform/wiki/Run-the-Demonstration)__


<table><tr><td border="0"><i>Information on this site was obtained from</i></td><td>
<a href="https://wiki.analog.com/"><img src="https://github.com/ArrowElectronics/arrow-adi-intel-psg/blob/master/images/ADI_Wiki.PNG" width="200" align="middle"/></a></td></tr></table>
