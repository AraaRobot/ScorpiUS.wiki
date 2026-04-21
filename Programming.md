# Overview
The robot is composed from three elements: an Arduino Mega 2560 microcontroller, a Raspberry Pi 5 and a laptop running Ubuntu 24.04 LTS.
The code base is composed of C++ and Python, the Pi and the laptop are running ROS2.

# Table of contents
[ROS2](#ROS2)

[Microcontroller](#Microcontroller)

[Communication protocol](#communication-protocol)

[Starting the robot](#starting-the-robot)


# ROS2
## Overview
This sections aims to help you setup your laptop and your raspberry Pi to run the robot. It also provides an in depth explanation of the program architecture and design choices. In total, there are 5 different nodes that are needed to run the robot. Two are running on the Pi and three on the laptop.

## Setup
### Setting up your laptop
The laptop runs ROS2 nodes under Ubuntu 24.04 LTS, we recommend installing it to your computer over using WSL because the native DDS is easier to use. You can watch [this](https://www.youtube.com/watch?v=WiW4KN2rNZY) tutorial to download Ubuntu onto your computer.

Once you have the OS setup you can run this command to setup your ROS2 workspace.
```bash
mkdir -p ~/scorpius_ws/src
cd ~/scorpius_ws/src
git clone https://github.com/AraaRobot/ScorpiUS.git
```
The workspace is where all the code, builds and logs will live. 

Next you can install all the dependencies using the provisons script:
```bash
cd ~/scorpius_ws/src/ScorpiUS/scripts
./provisions.sh
```

Next you need to [setup your environment variables](#environment-variables), they need to be the same on the Pi and the laptop.

Once all of that is done you are finally ready to build the code! To build the code:
```bash
cd ~/scorpius_ws
colcon build --symlink-install --cmake-args -DCMAKE_EXPORT_COMPILE_COMMANDS=ON
```
>[!TIP]
>If you are frequently building the repositery, you can add the build command as a function to your ~/.bashrc .
>Simply paste the build command and wrap it with function-name() { _build command_ }

>[!TIP]
>Having trouble building the code? Code that previously worked no longer does? Try cleaning your workspace by deleting your build/, install/ and log/ folders. This allows Colcon to do a full rebuild instead of only rebuilding changes.


### Setting up the Pi

We recommend using the official [Pi Imager](https://www.raspberrypi.com/software/) for this. Launch the app, select your Raspberry Pi, then select "Other general-purpose OS".

<img width="1194" height="700" alt="first_page" src="https://github.com/user-attachments/assets/756b3dd3-1b07-45a5-8851-f34514e0c3af" />

You can then select the "Ubuntu" option. Finally, choose between these 2 options:

<img width="1194" height="700" alt="second_page" src="https://github.com/user-attachments/assets/1b557d61-6c7c-464e-a9b9-0aad111bb95d" />

The Ubuntu Desktop 24.04 LTS option will allow you to use the RPi 5 with the usual desktop interface. If you plan to use the Pi as a computer, we recommend this option.

For this project, we used the Ubuntu Server 24.04 LTS option. Since we knew the Pi would be only on the robot and the GUI ran on a personal laptop, we didn't need anything else.

Choose according to your needs, either will work perfectly thanks to ROS 2.

Finally, select your SD card and finish the flash.

For the rest of the setup, follow the previous [laptop setup](https://github.com/AraaRobot/ScorpiUS/wiki/Programming#setup) section and the following [environment variables](https://github.com/AraaRobot/ScorpiUS/wiki/Programming#environment-variables).

### Environment variables
The environment variables need to be added to both your laptop and the Raspberry Pi so that they can be properly synchronised. We suggest adding them to your .bashrc instead of declaring them everytime you want to use the robot. To add them to your .bashrc use:
```bash
sudo nano ~/.bashrc
```
and paste:
```bash
source /opt/ros/jazzy/setup.bash
export ROS_DOMAIN_ID=6
export RMW_IMPLEMENTATION=rmw_cyclonedds_cpp
export RCUTILS_COLORIZED_OUTPUT=1
source ~/scorpius_ws/install/setup.bash #Change the path if you used a different folder
```


## Nodes
All the current nodes are listed below :
| Node | Location |
| ---- | -------- |
| [Communication](#communication-node) | Raspberry Pi 5 |
| [GUI](#GUI-node) | Laptop |
| [Tele-operation](#Teleop-node) | Raspberry Pi 5 |
| [Joystick](#Joy-nodes) | Laptop |
| [Input sim](#Input-simulation-node) | Laptop |
| [ROS-TCP-Endpoint](#ROS-TCP-Endpoint) | Laptop |

The launcher handling the laptop nodes is referred as *base* while the launcher handling the Raspberry Pi 5 is referred as *main*.

### Communication node
This node is responsible for communication with the Arduino. It's a python based node running PySerial. 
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
| Depth | 1 |
| Reliability | Reliable | 
| Durability | Transient local |
| Deadline | 1s |
| Lifespan | 1.5s | 
| Liveliness | Automatic |
| Liveliness_lease_duration| 1.5s | 

### GUI node

This node is responsible for the execution of the Qt user interface. The node runs fully in C++. 

 3 tabs are provided to have a full overview of the robot.

**Debug tab**:

This tab shows the teleop command for each servo

**Controller tab**:

This tab shows live inputs from the controller by subscribing to scorpius/joy. It also provides the ability to switch controller type and controller deadzone.

**Serial tab**:

This tab is used for controlling the communication node. From the widget, you can request available ports, connect to your desired port and see live status update on port health, Arduino health and jitter.

### Teleop node
This node is responsible for calculating the servomotors angles using the controller inputs in tele-operations.

#### Outputs:
Two topics are published by this node. The first one is scorpius/teleop, has a message named ServoAngles and is responsible of publishing the next angles the 12 servomotors should take. The second one is scorpius/step, which is responsible of sharing the step in millimeters each hexapod leg should make while walking. The step is only shown in the GUI to keep track of it since it is modifiable, its use is only in the calculations of the angles in the teleop node. For further comprehension of the angles sent by the teleop node, the ServoAngles message goes as follow:

| Variable | Type |
| -------- | - |
| vert_a | float32 |
| vert_b | float32 |
| vert_c | float32 |
| vert_d | float32 |
| vert_e | float32 |
| vert_f | float32 |
| horiz_a | float32 |
| horiz_b | float32 |
| horiz_c | float32 |
| horiz_d | float32 |
| horiz_e | float32 |
| horiz_f | float32 |

Each leg has a vertical servomotor, which moves the leg up or down, and a horizontal servomotor, whose job is to rotate the leg forward or backward. The leg A is set to be the first leg left of the hexapod head (front) and the rest in alphabetical order goes counterclockwise. In the teleop node, these values are stored in the class HexapodAngles and HexapodLegAngles which are also responsible of calculating the interpolation of these angles.

#### Inputs:
The teleop node is subscribed to the topic scorpius/joy and interprets the message Joy to modify its parameters:

| Parameter | Type | Description |
| --------- | ---- | ----------- |
| input vector | Vector2* | Values x and y defining the direction of the hexapod |
| speed | float | Value in positions/seconds the hexapod follows | 
| step | float | Value in millimeters that determines the linear step taken on the ground by the hexapod legs |

> *The Vector2 class is defined in the project and contains two floats (x and y) with basic 2D vector operations.

The input vector contains the horizontal and vertical values of the left joystick of the controller and is normalized as a protection. The speed is capped by a minimum and a maximum value, it changes in this range depending on the analog right trigger on the controller (R2). The speed is also capped by a minimum and a maximum value, but stays the same until it is incremented or decremented by STEP_CHANGE using the cross button on the left of the controller (up to increment, down to decrement). The default step value is 100 mm.

#### Logic:
The difference between a 12 servomotors and a 18 servomotors hexapod is that with three degrees of freedom per leg, the hexapod can go in any direction. With 2 servomotors per leg, the leg can only touch the ground doing an arc, which implies a small amount of perpendicular slippage:

<img width="230" height="280" alt="image" src="https://github.com/user-attachments/assets/cab9d88b-d485-4b7b-98dc-2a5d32028fe2" />

To counter this slipping, the hexapod simply takes smaller steps.

The hexapod move using the tripod gait walking logic, where 3 legs move at once while the 3 others support the body. This is the fastest moving strategy and the easiest to implement. To do so, the walk can be decomposed in 4 modular stages which makes it possible the go forward, backward, turn right and turn left:

<img width="800" height="187" alt="image" src="https://github.com/user-attachments/assets/576e736f-77ed-43ea-a5a3-68b840a25231" />

The logic goes as follow: the next target position (walking stage) is set based on the input vector and we simply interpolate between the current angles and the target angles of the servomotors. To make the steps more natural, the interpolation of the vertical servomotors, is a modular power function. To turn left or right, the middle leg turns in the same direction of its two neighbors instead of the opposite as shown above.

A variable named position_count defines the amount of positions between two waking stages. The teleop node then uses the speed to determine the time between each interpolated position shared.The ServoAngles message is published at a fixed OUTPUT_RATE to avoid recreating timers, but is only modified when the period is done.

#### Calculating the target angles (walking stage position angles)
The vertical servomotors have a set up angle and down angle value and switch in between those to define when they touch the ground (down angle) and when they are in the air (up angle).

The angle of the input vector tells the direction the hexapod needs to follow. When it is sufficiently close to 90° or -90°, the hexapod goes directly in the direction given and thus, the servomotors need an offset angle from their neutral position before taking their step. The input vector interpretation is illustrated in the following image where each movement state has a modular span of approximately 90°.

<img width="400" height="400" alt="image" src="https://github.com/user-attachments/assets/600c2866-0205-4b1b-855e-f2a41a38c550" />

The horizontal servomotor angles depend on the movement state. If the hexapod goes forward or backward, they need to set their neutral position with an offset perpendicular to the direction to go. This offset is named target_angle in the teleop node. If the hexapod is turning left or right, there is no notion of direction and the offset is then set to zero, making all horizontal servo start their step in their absolute neutral position. Then a step angle is calculated as the angle span a leg has to make to linearly travel the step defined earlier. This step angle is divided by two and added to or subtracted from the neutral position, making the positions where the legs are stepped forward or backward. 

> *Note:* Please see code for further mathematical comprehension.

### Joy nodes
These nodes handle the controllers. 

The first node is the joy_node, a package imported from the ros2 jazzy library. The outputs of the controllers are published by this node to base/joy/main_raw. To learn more about this package see the [official ROS2 documentation](https://docs.ros.org/en/ros2_packages/jazzy/api/joy/index.html).

The second node is the joy_formator node. This node formats the raw controller data, applies deadzones and is responsible for switching between the controllers at run time. Both joysticks use the same deadzone.

The joy_formator node provides a JoyConfig service on scorpius/joy_config:

Request Arguments:
| Argument | Type | Description |
| ------- | ------- | ------- |
| command | uint8 | Command type |
| deadzone | float32 | Deadzone value between 0 and 1 |
| type | string | Controller type |

Command types are given as followed:

```
uint8 SET_DEADZONE = 0
uint8 GET_DEADZONE = 1
uint8 SET_TYPE = 2
uint8 GET_TYPE = 3
```

Response:
| Argument | Type | Description |
| ------- | ------- | ------- |
| success | bool | Request success |
| response | string | Normal log response |
| deadzone | float32 | Deadzone value |

### Input simulation node
This node needs to be launched as a supplement and simulates changes in the inputs. It is a simple node that mainly modifies the input vector. To do so, it publishes on the topic scorpius/joy in the message Joy new normalized float vector values of x and y. 

### ROS-TCP-Endpoint
The project is linked to a [Unity real-time simulation](#3D-simulation) and requires this endpoint from the [ROS-TCP-Endpoint repository](https://github.com/Unity-Technologies/ROS-TCP-Endpoint) to permits the simulation to read the message ServoAngles of the scorpius/teleop topic and copy the angles read. 

## 3D simulation
The sub-module scorpius_tcp contains the 3D simulation made with Unity and scripts written in C#. This real-time simulation has a simple scene composed of a physical hexapod, a ground platform, a moving camera and a solar light. The hexapod is made out of multiple bodies linked with joints. Each leg has 2 scripts serving as servomotors and making the same vertical and horizontal movement as the physical hexapod robot. Another script has the same role as the Arduino as to distribute the 12 servomotor angles. A manager also has a ROS Connection script that handles the WiFi connection with ROS2 and a Subscriber script which transmit the received angles to the Arduino script. 

To communicate with the teleop ROS2 node, unity requires the package [ROS-TCP-Connector](https://github.com/Unity-Technologies/ROS-TCP-Connector) and ROS2 needs the [ROS-TCP-Endpoint](#ROS-TCP-Endpoint) node.

### Requirements
To run the simulation the following are necessary:
- Unity (the simulation run directly in the Unity editor to make it more modular).
- The [ROS-TCP-Connector](https://github.com/Unity-Technologies/ROS-TCP-Connector) package of the [Unity-Robotics-Hub](https://github.com/Unity-Technologies/Unity-Robotics-Hub) installed in Unity.

### Running the simulation
1) Open the project in the Unity editor.
2) Ensure the messages are correctly built in the Robotics window.
3) Ensure the Ros IP address and the Ros port of the ROS Connection script are matching the [ROS-TCP-Endpoint node](#ROS-TCP-Endpoint) launch file.
4) Connect an input entry (Bluetooth controller or [Input simulation node](#Input-simulation-node))
5) Run the simulation (it should connect immediately and read the incoming ServoAngles message) 

The hexapod should copy the angles received in the ServoAngles message.

# Microcontroller

## Flashing the Arduino
To flash the Arduino, use the platform IO extension in VS code. For your convenience, 3 environment are provided. 

>[!WARNING]
>When flashing the Arduino, make sure that the **serial node** on the Pi is **closed**

Release:

This is the environment to use when running normally with the ROS2 comm node running. Serial messages are all encoded hex which can be viewed (still encoded) in the platform IO serial monitor or using the comm node.

Debug:

This environment is used for debugging, it provides human readable text in the platform IO serial monitor as well as the encoded HEX version. You can use this environment when you plug the Arduino directly into your laptop instead of using the raspberry Pi.

Manual:

This environment is used to test individual servos manually using keyboard inputs from your laptop. Serial messages are provided in human readable format on the platform IO serial monitor.


# Communication Protocol

## Packet structure
```
HEAD 0xAA

LEN (1 byte)

DATA:

    MSG TYPE (1 byte)

    MSG CONTENT (LEN - 1 byte)

CHECKSUM (1 byte)

TAIL 0xBB
```
## Message types

COMMAND 0x00

    From: Pi

    To: Arduino

    Content: 13 bytes representing servo angles


INFO 0x01

    From: Arduino

    To: Pi

    Content: 1 byte representing info code (use lookup table)


ERROR 0x02

    From: Arduino

    To: Pi

    Content: 1 byte representing error code (use lookup table)


HEARTBEAT 0x03

    From: Arduino

    To: Pi

    Content: Empty (only send msg type)


STATE 0x04

    From: Pi

    To: Arduino

    Content: 1 byte representing state to change to


### MSG LOOKUP TABLE

INFO

| Code   | Meaning     |
| ------ | ------------- |
| 0x01   | Init complete |
| 0x02   | Servos Homed |

ERROR

| Code   | Meaning     |
| ------ | ------------- |
| 0x01   | Received invalid packet length |
| 0x02   | Checksum mismatch |
| 0x03   | Packet dropped |
| 0x04   | Wrong msg type |
| 0x05   | Invalid COMMAND (0x00) received |
| 0x06   | Tried to send invalid command |
| 0x07   | Invalid servo ID |
| 0x08   | Received invalid state |

STATE

| Code   | Meaning     |
| ------ | ------------- |
| 0x01   | Home |
| 0x02   | Running |
| 0x03   | Reboot |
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
