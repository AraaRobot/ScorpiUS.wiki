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

**Service 1**: _Scorpius/Serial_Config_:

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


**Service 2**: _Scorpius/Port_List_:

This service returns all available serial ports, i.e. ports with non null description

Request Arguments:

None

Response:
| Argument | Type | Description |
| ------- | ------- | ------- |
| Ports | string[] | Port addresses |
| Descriptions | string[] | Port descriptions |


**Topic 1**: _Scorpius/Serial_Status_:

This topic publishes the status of the serial connection and the Arduino. The ok bool represents the connection and the message field represents any message received from the serial port

Message:
| Argument | Type | Description |
| ------- | ------- | ------- |
| ok | bool | Status of serial port |
| message | string | message received on the serial port |

**Topic 2**: _Scorpius/Serial_heartbeat_:

This topic publishes the heartbeat received from the serial port. The Arduino sends beats at 2 Hz and a watchdog timer on the Pi ensures it never goes over 1s, otherwise it should be considered passed deadline. The publisher uses custom Quality of Service (QoS) to ensure maximum robustness and runs compatibility checks on subscribers.

Message:
| Argument | Type | Description |
| ------- | ------- | ------- |
| Alive | bool | Heartbeat correctly received |
| Seq | int | Sequence number (DDS reliability) |
| Stamp | builtin_interfaces/time | Heartbeat time stamp (Jitter detection) |

Quality of Service:
| Setting | Value |
| ------- | ------- |
| History | Keep last |
| Depth | 1s |
| Reliability | Reliable | 
| Durability | Transient local |
| Deadline | 1s |
| Lifespan | 1.5s | 
| Liveliness | Automatic |
| Liveliness_lease_duration| 1.5s | 


# Microcontroller

## Flashing the Arduino
The arduino is flashed using the platform IO extension in VS code. 3 environments are provided for different types of builds.

>[!WARNING]
>When flashing the Arduino, make sure that the **serial node** on the Pi is **closed**

Release:

This is the environment to use when running normally with the ROS2 comm node running. Serial messages are all encoded hex which can be viewed (still encoded) in the platform IO serial monitor or using the comm node.

Debug:

This environment is used for debugging, it provides human readable text in the platform IO serial monitor as well as the encoded HEX version. You can use this environment when you plug the Arduino directly into your laptop instead of using the raspberry Pi.

Manual:

This environment is used to test individual servos manually using keyboard inputs from your laptops. Serial messages are provided in human readable format on the platform IO serial monitor.


# Communication Protocol

# Starting the robot
On the Pi:
```bash
ros2 launch scorpius_main main.launch.py
```

On your laptop:
```bash
ros2 launch scorpius_main base.launch.py
```

For the simulation:
```bash
ros2 launch scorpius_sim sim.launch.py
```
