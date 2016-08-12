# Migration guide

DynamixelSDK 3.x has been improved in various ways from DynamixelSDK 1.x and 2.x.

if you are coming for previous version of Dynamixel SDKs, go to the [E-manual support page](http://support.robotis.com/en/)

## 1. All in One
### 1.1 Controllers
#### 1.1.1 Hardwares

Dynamixel SDK 1.x, 2.x were developed for Desktop and Laptop. When the SBCs became famous, and many users was going to use Dynamixels in SBC mixed platforms, previous SDKs couldn't support fully on their demands. Dynamixel SDK 3.x has been developed by testing on the various platforms has been scheduled to be tested with several SBCs. Check the list that shows [tested SBCs](https://github.com/ROBOTIS-GIT/DynamixelSDK/wiki/2.1-Dynamixel-Controller).

#### 1.1.2 OS

In the previous SDKs, there was much versions that could be used in each OS types (Windows and Linux), and their codes were different with each others. The users who want to change their development environment had a hard time to modify the codes by themselves. Or, if there was the OS that couldn't be supported by the previous SDKs, the users should be the explorers. SDK 3.x makes the program run with the same code on different OS. SDK 3.x was tested in various [OS](https://github.com/ROBOTIS-GIT/DynamixelSDK/wiki/2.1-Dynamixel-Controller), and will be tested further. 

### 1.2 Languages

The SDK 3.x expands its support to the Python and the Java programming language, but pulls out of the Visual Basic.

### 1.3 Dynamixel Protocols

Previous SDK sources were separated by two protocols: 1.x and 2.x. Using SDK 3.x, the users can select the protocol in the source code rather than selecting the API library.   

## 2. SDK Examples

The SDK 3.x has over 10 example source codes in each languages, which is necessary for using all functions that Dynamixels have. It provides by 7 [languages](https://github.com/ROBOTIS-GIT/DynamixelSDK/wiki/4.-SDK-Example) (C, C++, C#, Python, Java, MATLAB, LabVIEW), two OS (Windows and Linux, except C# and LabVIEW).   

## 3. Multi Port

Previous SDKs could open only one serial port. The users didn't have a choice to control Dynamixels that have same ID number, for example. SDK 3.x opens the serial ports as much as the users want.

* Dynamixel SDK 2.x

None

* Dynamixel SDK 3.x

```cpp
// Initialize PortHandler instance
// Set the port path
// Get methods and members of PortHandlerLinux or PortHandlerWindows
dynamixel::PortHandler *portHandler1 = dynamixel::PortHandler::getPortHandler(/dev/ttyUSB0);
dynamixel::PortHandler *portHandler2 = dynamixel::PortHandler::getPortHandler(/dev/ttyUSB1);

// Open port1
portHandler1->openPort();

// Open port2
portHandler2->openPort();
```

## 4. Sync / Bulk Read and Write

Previously, SDKs didn't have or had lack of APIs for Sync and Bulk Read Write, which are used for controlling multiple Dynamixels simultaneously. SDK 3.x has now all functions for using them in modularized form.

* Dynamixel SDK 2.x

```cpp
// Make syncwrite packet
dxl_set_txpacket_id(BROADCAST_ID);
dxl_set_txpacket_instruction(INST_SYNC_WRITE);
dxl_set_txpacket_parameter(0, P_GOAL_POSITION_L);
dxl_set_txpacket_parameter(1, 2);
for( i=0; i<NUM_ACTUATOR; i++ )
{
  dxl_set_txpacket_parameter(2+3*i, id[i]);
  dxl_set_txpacket_parameter(2+3*i+1, dxl_get_lowbyte(dxl_goal_position));
  dxl_set_txpacket_parameter(2+3*i+2, dxl_get_highbyte(dxl_goal_position));
}
dxl_set_txpacket_length((2+1)*NUM_ACTUATOR+4);

// Send syncwrite packet
dxl_txrx_packet();
```

* Dynamixel SDK 3.x

```cpp
// Initialize GroupSyncWrite instance
dynamixel::GroupSyncWrite groupSyncWrite(portHandler, packetHandler, ADDR_MX_GOAL_POSITION, LEN_MX_GOAL_POSITION);

// Allocate goal position value into byte array
param_goal_position[0] = DXL_LOBYTE(dxl_goal_position);
param_goal_position[1] = DXL_HIBYTE(dxl_goal_position);

// Add Dynamixel goal position value to the Syncwrite parameter storage
groupSyncWrite.addParam(DXL1_ID, param_goal_position);
groupSyncWrite.addParam(DXL2_ID, param_goal_position);

// Syncwrite goal position
groupSyncWrite.txPacket();

// Clear syncwrite parameter storage
groupSyncWrite.clearParam();
```

## 5. Library for ROS

SDK 3.x is available for ROS system as a [Dynamixel API Library](http://wiki.ros.org/dynamixel_sdk). 

## 6. Code Style

SDK 3.x source code and its ROS examples, such as the source codes for Thormang, ROBOTIS-OP, ROBOTIS-Manipulator, have unified coding style ([Google C++ code style](https://google.github.io/styleguide/cppguide.html)).