# Overview
The hexapod is in the shape of a scorpion. The 6 [legs](#Legs) and the [tail](#Tail) are disposed approximately as the one of a real scorpion. Even if the scope of the project, at this stage of development, was to build a functional hexapod, the goal of the robot was to be able to administer medicine efficiently with it's [stinger](#Stinger).

# Body
_insert photo of the body here_

- The body is approximately in a rectangular shape with 3 extensions on each of the long sides (6 in total) for the 6 shoulder servomotors. The 2 middle extensions are pointing straight out. The other 4 extensions are angled 30 degrees outwards.

- The body is composed of 2 plywood plate for a total thickness of 9 mm. 


## Positioning of electrical components on the body

- For the drive of the motors, it was decided to place it in the middle of the body since all of the 13 motors on the robot have to connect to it, so by placing it in the middle, the average distance between the motors and the drive is reduced which saves us from using extension cords.

- Since the Raspberry-Pi and the Arduino Mega are the two biggest components on the robot, the team chose to place them one over the other to save space for the other components. The Arduino is placed over the RPi because the RPi is bigger and heavier and the Arduino has a lot of connection to which we wanted to keep an easy access.


# Legs
embout de TPU

Each leg is motorized by 2 servomotors. The first servomotor is the shoulder, it rotates in the axle perpendicular to the ground. The second servomotor is the knee, it controls the 4 bars mechanism. 

_insérer une photo du mécanisme à 4 barres_

This mechanism controls the up and down movements of the leg (movement so the leg is touching the ground or not). The 4 bars mechanism also help to create a natural up and down movement, contrary to if the feet of the leg was directly attached to the knee servomotor.

_insérer une photo de la trajectoire du pied de la patte comme lros de la presentaiton de mi-session_

Each feet of each legs has a TPU end piece. It increase the grip of the hexapod.

# Tail


pulley and ropes

base of the tail

marker at the end of the tail to simulate the tool of the hexapod

# Stinger
The stinger of the scorpion is replace by a marker. The functionality of the stinger is yet to be determined, but it could be a medical stinger to administrate medicine.

# BOM