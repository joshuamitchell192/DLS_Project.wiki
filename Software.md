## System Overview
---
The software consists of two main parts, software for the embedded microcontroller that executes instructions, moves the stage and reads / collects data, and the pyQt5 graphical user interface which sends instructions to and receives data from the microcontroller.

![Block Diagram](images/SoftwareBlockDiagram.png)

## Queue
---
The roll of the queue system to store the instructions and data that are received through the UART serial connection and then to feed these instructions into the event loop. It ensures that instructions are reliably captured, executed in order and gives the program the ability communicate with the client serial connection asynchronously.

The queue system contains two separate queue object instances. The first is the program queue which has the job of capturing instructions for temporary storage so they're only executed when instructed. This ensures that a list of instructions can be sent to the microcontroller before any execution occurs.

The second is the main queue which is directly tied to the event loop such that if an instruction is added to the queue whilst idle, then it will be executed immediately, so instructions may be executed before the next has been loaded into the queue.

## Instructions
---
### <u>Instruction formatting</u>
Each instruction is stored within the queue as the string that was received from the client. A valid instruction contains the Gcode instruction followed by the instructions accompanying parameters where the instruction and parameters are all spaced separated.

`G01 X10 Y35 Z55`

`S1 8`


### <u>Wait / System Instructions</u>
Most instructions are added to the queue, parsed and executed within the event loop


## Event Loop
---
Our implementation of the event loop is just like any other event loop design pattern


### <u>Instruction Parsing</u>


## Serial Communication
---
### Overview
The Qt GUI uses the PySerial library as a dependency for serial communication with the microcontroller. The microcontroller receives instructions and send sampling data using an interrupt driven UART connection. By default the connection uses the configuration:

baudrate: 115 200 bps<br/>
bytesize: 8 bits<br/>
parity: odd<br/>
stopbits: 2<br/>
timeout: 200

Using the baudrate of 115,200 bps reduced the frequency of transmission errors compared to 57,600 bps.

### Establishing connection



### <u>Sampling Data</u>
For each sample of data collected when send 5 pieces of information, the sample flag, the sample value, time, position and crc value.

![Sample Data Packet Diagram](images/DataPacket.png)
### State Flags
There are 3 state flags that are used to indicate to the GUI what to expect from the received data. This includes sample data, idle (tells the gui not to expect more data and is the default state), and calibration.
### Serialization
All data sent over the serial connection is sent as 8 bits at a time due to the limitation of UART. Thus, each piece of data is serialized into an array of bytes where sample values are 16 bits, and floats like time and position are 32 bits. Once read by the GUI they're then reconstructed into their original data types.
### Crc
To be able to detect transmission errors so that we can ensure that data is sent accurately and reliable a crc 16 bit error checking code is sent with all data packets. 


## Motor Driver
---
### Function of the motor driver

#### Calibration

#### Movement
### Offsets

#### Sampling at position

### How the driver maintains state of the stage

### Sampling Configuration
