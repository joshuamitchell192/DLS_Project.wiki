# Installation and Setup

## Hardware Setup

Throughout the development of the project, we used the texas instruments Tiva TM4C123GH6PM Microcontroller. Thus, these hardware setup instructions will only apply to this microcontroller.

![Wiring Diagram](images/wiringDiagramDLS.png)

### Wiring the motor driver:
* PA6 and PA7 connect to M0 and M1 on the driver for sending information from the tiva to configure the stepper motor's microstep resolution with the following configs:
  * (M0, M1)
  * (Low, Low) - full step
  * (High, Low) - half step
  * (Low, High) - quarter step
* PA2 connects to the "Step" pin to send a signal to the driver to step the motor to the next position
* PA3 configures the direction of the stepper motor where:
  * Low - clockwise
  * High - anticlockwise
* VMOT and GND MOT connect directly to the positive and negative 12V power supply terminals
* GND Logic connects to one of the microcontroller's GND pins.
### Limit Switches:
* Both PB GPIO pins connect to the N0 limit switch pins with ground connected in parallel with a 1 Ω resistor inbetween.
* The C pin on the limit switches connects directly to one of the microcontroller's 3.3v pins.

### Stepper Motor
* (A1, B1) and (A2, B2) connect to the separate bipolar stepper motor coils

---
## GUI

### <u>Executable</u>
1. Unzip the DLS.zip file into your preferred installation location
2. Run the DLS.exe file

### <u>Source Code</u>
1. Install the latest version of python 3
2. pip install the following libraries
   1. PyQt5
   2. matplotlib
   3. numpy
   4. pathlib
   5. pyserial
   6. pycrc
3. Run the program from the GUI folder with the command:
<br/>```python app.py```
  
---
## Terminal Mode
Terminal Mode allows you to use a SSH client to send off individual commands to the microcontroller for custom behaviour. Only instructions specified within the instruction.py and Instruction.cpp files collectively may be used. The format for each command is as follows:

<code>instruction x<sub>1</sub> x<sub>2</sub> ... x<sub>n</sub>\n</code>

Other debugging commands that have been implemented for use include:
* ```state\n``` - prints all state variables of the microcontroller.
* ```p\n``` - prints all elements in the queue from front to end.

In order to enable terminal mode you must change the settings.ini file to include "terminalmode = true" under [Default] and the boolean variable "terminalMode" in main.cpp must be set to true. 

<br/>Examples of programs to use are:
* Windows:
  * PuTTY - (use Ctrl + J to enter newline characters)
* Mac:
  * Termius