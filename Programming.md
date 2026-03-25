# Overview
The robot is composed from three elements: an Arduino Mega 2560 microcontroller, a Raspberry Pi 5 and a laptop running Ubuntu 24.04 LTS.
The code base is composed of C++ and Python, the Pi and the laptop are running ROS2.

# Table of contents
[ROS2](#ROS2)

Microcontroller

Communication protocol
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


# Microcontroller

# Communication Protocol
