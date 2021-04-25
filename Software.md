## System Overview
---
The software consists of two main parts, software for the embedded microcontroller that executes instructions, moves the stage and reads / collects data, and the pyQt5 graphical user interface which sends instructions to and receives data from the microcontroller.

#### Journey of an instruction to receiving sample data:
1. The user inputs their desired information for a scan between program.
   * 
2. 

#### <u>System Block Diagram</u>
![Block Diagram](images/SoftwareBlockDiagram.png)

## Qt GUI
---



## Queue
---
The roll of the queue system to store the instructions and data that are received through the UART serial connection and then to feed these instructions into the event loop. It ensures that instructions are reliably captured, executed in order and gives the program the ability communicate with the client serial connection asynchronously.

The queue system contains two separate queue object instances. The first is the program queue which has the job of capturing instructions for temporary storage so they're only executed when instructed. This ensures that a list of instructions can be sent to the microcontroller before any execution occurs.

The second is the main queue which is directly tied to the event loop such that if an instruction is added to the queue whilst idle, then it will be executed immediately, so instructions may be executed before the next has been loaded into the queue.

The length of both queues by default are set to 300 items with an instruction size of 50. Both values can be updated in the queue header file. This means that at most 300 instructions can be stored on the microcontroller before the queue begins to overwrite itself. The queue used a fixed amount of memory and cycles back to the start of the queue so instructions can be added indefinitely within it's memory bounds.

### Functions
1. enqueue: Adds an item to the end of the queue
2. dequeue: Removes the first item on the queue
3. peek: Returns the first item on the queue
4. printToSerial: Writes all items within the queue to the serial connection from front to rear.
5. get: Returns a item at a specific index
6. clear: Dequeues every item from front to rear.

### <u>Instruction formatting</u>
Each instruction is stored within the queue as the string that was received from the client. A valid instruction contains the Gcode instruction followed by the instructions accompanying parameters where the instruction and parameters are all spaced separated.

`G01 X10 Y35 Z55`

`S1 8`


### <u>Wait / System Instructions</u>
Most instructions are added to the queue, parsed and executed within the event loop but some


## Event Loop
---
Our implementation of the event loop is just like any other event loop design pattern. At each loop iteration the queue is checked to see if it's empty.


### <u>Instruction Parsing</u>


## Serial Communication
---

The Qt GUI uses the PySerial library as a dependency for serial communication with the microcontroller. The microcontroller receives instructions and send sampling data using an interrupt driven UART connection. By default the connection uses the configuration:

baudrate: 115 200 bps<br/>
bytesize: 8 bits<br/>
parity: odd<br/>
stopbits: 2<br/>
timeout: 200

Using the baudrate of 115,200 bps reduced the frequency of transmission errors compared to 57,600 bps.

### <u>Sampling Data</u>
* For each sample of data collected when send 7 pieces of information, the sample flag, the sample value, time, position and crc values for all sample data values. 

* The ordering of bits and byte arrays use a big endian order, such that most significant bits are sent first, from left to right.

![Sample Data Packet Diagram](images/DataPacket.png)
### <u>State Flags</u>
There are 3 state flags that are used to indicate to the GUI what to expect from the received data. This includes sample data, idle (tells the gui not to expect more data and is the default state), and calibration.
### <u>Data Serialization</u>
All data sent over the serial connection is sent as 8 bits at a time due to the limitation of UART. Thus, each piece of data is serialized into an array of bytes where sample values are 16 bits, and floats like time and position are 32 bits. Once read by the GUI they're then reconstructed into their original data types. 

### <u>CRC Error Checking</u>
To be able to detect transmission errors to ensure that data is sent accurately and reliable, a crc 16 bit error checking code is sent with all int and float data packets. The code is calculated on the array of bytes for each data type and sent as a short data type to the GUI. 
#### <u>Implementation</u>
We use a table driven, software implementation of crc error checking with the [pycrc](https://pypi.org/project/pycrc/) python library. It's docs can be found [here](https://pycrc.org/).

The default polynomial used is a 0x8005, which has reflect-in and reflect-out set to true so that the input message and checksum are reflected for the purpose of better algorithm efficiency. 


## Motor Driver
---
### Function of the motor driver

#### Calibration

#### Movement
### Offsets

#### Sampling at position

### How the driver maintains state of the stage

### Sampling Configuration

## Limitations
---
* Using a scan between configuration of both low sample duration and low step length between samples begins to reach the limits of how quickly the Qt GUI can keep up with the number of packets being received and processed. This is due to the pipeline of reading data from the buffer, completing crc remainder values, reconstructing it into it's respective data type and saving data to the sample data model. This results in the data visually falling behind from the microcontroller when plotting on the matplotlib canvas. This isn't a significant issue because data isn't lossed unless the distance for a scan between is long This is the point when the receive buffer is overun. The issue can be alleviated by increasing the buffer size with the pyserial set_buffer_size method.
* 
