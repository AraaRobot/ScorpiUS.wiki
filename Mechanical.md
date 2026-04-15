# Overview
The hexapod is in the shape of a scorpion. The 6 [legs](#Legs) and the [tail](#Tail) are disposed approximately as the one of a real scorpion. Even if the scope of the project, at this stage of development, was to build a functional hexapod, the goal of the robot was to be able to administer medicine efficiently with it's [stinger](#Stinger).

All of the solid parts that are 3D printed, are printed with _Bambulab PLA basic_.

# Body
_insert photo of the body here_

- The body is approximately in a rectangular shape with 3 extensions on each of the long sides (6 in total) for the 6 shoulder servomotors and a platform at its back end which will hold the tail. The 2 middle extensions are pointing straight out. The other 4 extensions are angled 30 degrees outwards.

- The body is composed of 2 plywood plates for a total thickness of 9 mm. The plywood body was chosen because it is cheaper than acrylic or 3D printing in PLA. 


## Positioning of electrical components on the body

- For the motor drive, it was decided to place it in the middle of the body since all of the 13 motors on the robot have to connect to it, so by placing it in the middle, the motors of the external legs and the drive are close enough, which saves us from using extension cords.

- Since the Raspberry-Pi and the Arduino Mega are the two biggest components on the robot, the team chose to place them one over the other to save space for the other components. The Arduino is placed over the RPi because the RPi is bigger and heavier and the Arduino has a lot of connection to which we wanted to keep an easy access.

- 3D printed fences are used to lock the Raspberry-Pi's case in place. The Arduino Mega is screwed on a 3D printed plate which is held over the RPi by four pillers.

- The 2 bucks have a case to protect them from all the things that might move (tail, wires, etc.) during the robots movements and to protect their environnement from the heat they produce.




# Legs
embout de TPU

Each leg is motorized by 2 servomotors. The first servomotor is the shoulder, it rotates in the axle perpendicular to the ground. The second servomotor is the knee, it controls the 4 bars mechanism. 

_insérer une photo du mécanisme à 4 barres_

This mechanism controls the up and down movements of the leg (movement so the leg is touching the ground or not). The 4 bars mechanism also help to create a natural up and down movement, contrary to if the feet of the leg was directly attached to the knee servomotor.

_insérer une photo de la trajectoire du pied de la patte comme lros de la presentaiton de mi-session_

Each feet of each legs has a TPU end piece. It increase the grip of the hexapod. They are 3D printed with _Bambulab TPU 95A HF_.

_insérer une photo des embouts de TPU_

# Tail

## Pieces descriptions
### Tail drawing
<img width="526" height="778" alt="image" src="https://github.com/user-attachments/assets/5407199d-16cc-4242-9107-b2191299f5ad" />
### BOM
| Item | Name               | Quantity |
|------|--------------------|----------|
| 1    | First_Part         | 1        |
| 2    | Middle_Parts       | 5        |
| 3    | Dart               | 1        |
| 4    | Last_Middle_Part   | 1        |
| 5    | Base V2            | 1        |
| 6    | Pulley             | 1        |
| 7    | Tail_Rod           | 1        |
| 8    | Rod_Fasteners      | 2        |
| 9    | Body               | 1        |
| 10   | Shaft_Motor_V2     | 1        |
| 11   | Servo_Motor_MG996R | 1        |
| 12   | Pulley_Motor       | 2        |
| 13   | Support_Servo_Tail | 1        |
| 14   | arm_round          | 1        |
| 15   | Timing_Belt        | 1        |

## Operation mode

The tail has multiple movement transmission that complete each other to make a controlled movement. Here are the transmissions:
1. The motor under the body moves a 3D printer gear. 
2. This gear is connected to the double pulley's shaft by a timing belt that matches the gear. 
3. The pulley has two ropes that goes in different ways. That means that if the motor turns clockwise, the rope at the bottom will tend and the other rope will loosen and inversely. This will make the tail go up or down.
4. The tail is made like a chain that is stopped on one side at 10 degrees. This makes it easier to assemble and force an initial position.

## Stinger

The stinger, for security reasons, is a marker compressed by 2 screws to make sure it doesn't move when applying forces. The original idea were to make a tail that can give vaccine or perform other medicine manoeuvre. 

For vaccine and future improvements, a cover could be added. This could also contain a touch sensor, so the tail gives a shot when it senses the human hand.  

# CAD
*SECTION IS NOT COMPLETE*
The files with all the parts of the hexapod are in the section_________*insert the section where the file are*____________. The numbers of parts that are needed to build the complete hexapod are listed in the [BOM](#BOM) section.


# BOM