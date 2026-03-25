# Overview
The robot is composed from three elements: an Arduino Mega 2560 microcontroller, a Raspberry Pi 5 and a laptop running Ubuntu 24.04 LTS.
The code base is composed of C++ and Python, the Pi and the laptop are running ROS2.

# Table of contents
[ROS2](#ROS2)

Microcontroller

Communication protocol

Starting the robot


# ROS2
## Overview
There are a total of 5 nodes needed to run the robot. Two are running on the Pi and three on the laptop.

## Setup
Setting up your laptop
Setting up the Pi
DDS/Ros domain id

## Nodes
### Communication node
This node is responsible for communication with the Arduino. It's a python node based on PySerial. 
It's using the [Communication Protocol](#Communication-Protocol) described lower.
The node provides two services and two topics.

**Service 1**: _Scorpius/Serial_Config_

This service is used to open the serial port.

Request Arguments:
| Argument | Type | Description |
| ------- | ------- | ------- |
| port | string | USB port where the Arduino is connected |
| baud | int32 | Baudrate (default 115200) |
| timeout | int32 | Port timeout in seconds (default 1 second) |

Response:
| Argument | Type | Description |
| ------- | ------- | ------- |
| Result | bool | Connection Success or Fail |
| Response | string | Reason for failure |

**Service 2**: _Scorpius/Port_List_


# Microcontroller

# Communication Protocol

# Starting the robot
On the Pi:
```bash
ros2 launch scorpius_main main.launch.py
```
