# Overview
The hexapod is in the shape of a scorpion. The 6 [legs](#Legs) and the [tail](#Tail) are disposed approximately as the one of a real scorpion. Even if the scope of the project, at this stage of development, was to build a functional hexapod, the goal of the robot was to be able to administer medicine efficiently with it's [stinger](#Stinger).
<img width="696" height="566" alt="image" src="https://github.com/user-attachments/assets/906752ff-3d1f-4979-9900-81c69f01f83e" />


All of the *SOLID* parts that are 3D printed, are printed with _Bambulab PLA basic_.

# Body
<img width="427" height="314" alt="image" src="https://github.com/user-attachments/assets/ea85e9a4-8b49-4d2a-a411-04eee519eaad" />

- The body is approximately in a rectangular shape with 3 extensions on each of the long sides (6 in total) for the 6 shoulder servomotors and a platform at its back end which will hold the tail. The 2 middle extensions are pointing straight out. The other 4 extensions are angled 30 degrees outwards.

- The body is composed of 2 plywood plates for a total thickness of 9 mm. The plywood body was chosen because it is cheaper than acrylic or 3D printing in PLA. 

## BOM

| Item | Name                                  | Quantity |
|------|---------------------------------------|----------|
| 1    | Frame                                 | 1        |
| 2    | Servo_Motor_MG996R                    | 16       |
| 3    | Shoulder_under_V2.2                   | 6        |
| 4    | Shoulder_V2.2                         | 6        |
| 5    | arm_2pad                              | 6        |
| 6    | Pivot_pyramid_V1                      | 12       |
| 7    | Pivo_shoulder_V2                      | 6        |
| 8    | L_Servo V2                            | 6        |
| 9    | L_front V2                            | 6        |
| 10   | L_back V2                             | 12       |
| 11   | Rubber_feet_V2                        | 6        |
| 12   | Tibia_V2                              | 6        |
| 13   | Triangle_V2                           | 12       |
| 14   | arm_round                             | 8        |
| 15   | Spacer_V2                             | 6        |
| 16   | Pivot_base_V2                         | 6        |
| 17   | Pi_fence                              | 3        |
| 18   | Rasberry-Pi                           | 1        |
| 19   | Drive_Servo                           | 1        |
| 20   | Small_Pi_fence                        | 1        |
| 21   | Small_buck_converter                  | 1        |
| 22   | Protection_big_buck_converter         | 1        |
| 23   | Protection_small_buck_converter       | 1        |
| 24   | Arduino_support_V2                    | 4        |
| 25   | Arduino_platform                      | 1        |
| 26   | Arduino_Mega                          | 1        |
| 27   | Base_V2                               | 2        |
| 28   | Support_Servo_Tail                    | 2        |
| 29   | D_shaft                               | 1        |
| 30   | Pulley_Motor                          | 4        |
| 31   | Shaft_Motor_V2                        | 2        |
| 32   | Pulley                                | 2        |
| 33   | First_Part                            | 1        |
| 34   | Middle_Parts                          | 4        |
| 35   | Dart                                  | 1        |
| 36   | Last_Middle_Part                      | 1        |
| 37   | Tail_Rod                              | 1        |
| 38   | Rod_Fasteners                         | 2        |
| 39   | Body                                  | 1        |
| 40   | Timing_Belt                           | 1        |
| 41   | Protection_second_big_buck _converter | 1        |



## Positioning of electrical components on the body

- For the motor drive, it was decided to place it in the middle of the body since all of the 13 motors on the robot have to connect to it, so by placing it in the middle, the motors of the external legs and the drive are close enough, which saves us from using extension cords.

- Since the Raspberry-Pi and the Arduino Mega are the two biggest components on the robot, the team chose to place them one over the other to save space for the other components. The Arduino is placed over the RPi because the RPi is bigger and heavier and the Arduino has a lot of connection to which we wanted to keep an easy access.

- 3D printed fences are used to lock the Raspberry-Pi's case in place. The Arduino Mega is screwed on a 3D printed plate which is held over the RPi by four pillers.

- The 2 bucks have a case to protect them from all the things that might move (tail, wires, etc.) during the robots movements and to protect their environnement from the heat they produce.




# Legs
<img width="478" height="538" alt="image" src="https://github.com/user-attachments/assets/eb451180-86bd-48b1-adb6-b858221fca00" />

### BOM
| Item | Name                | Quantity |
|------|---------------------|----------|
| 1    | Servo_Motor_MG996R  | 1        |
| 2    | Shoulder_under_V2.2 | 1        |
| 3    | Shoulder_V2.2       | 1        |
| 4    | arm_2pad            | 1        |
| 5    | Pivot_pyramid_V1    | 2        |
| 6    | Pivo_shoulder_V2    | 1        |
| 7    | L_Servo V2          | 1        |
| 8    | L_front V2          | 1        |
| 9    | L_back V2           | 2        |
| 10   | Rubber_feet_V2      | 1        |
| 11   | Tibia_V2            | 1        |
| 12   | Triangle_V2         | 2        |
| 13   | arm_round           | 1        |
| 14   | Spacer_V2           | 1        |
<img width="345" height="385" alt="image" src="https://github.com/user-attachments/assets/836161ed-dfe3-4540-98b3-eeceb28b3f0c" />

Each leg is motorized by 2 servomotors. The first servomotor is the shoulder, it rotates in the axle perpendicular to the ground. The second servomotor is the knee, it controls the 4 bars mechanism. 

This 4 bar mechanism controls the uplift and downlift movements of the leg (movement that the leg does for touching the ground or not). The 4 bars mechanism also help to create a natural up and down movement, contrary to the alternative where the feet of the leg was directly attached to the knee servomotor (the circular movement would follow a arc with a greater radius).

<img width="390" height="372" alt="image" src="https://github.com/user-attachments/assets/d4f1dc7e-c781-4f66-9efd-cb46f1f37d1c" />

Each feet of each legs has a TPU end piece. It increase the grip of the hexapod. They are 3D printed with _Bambulab TPU 95A HF_.
There is also a variant in a diffrent material : silicone. The end piece in silicone is made with a mold printed in PLA.
The TPU version offer little grip and the silicone version offer a greater grip on the ground.

<img width="362" height="259" alt="image" src="https://github.com/user-attachments/assets/c8f4d6cd-c108-4f58-a10b-94872a1c2634" />

# Tail

## Pieces descriptions
### Tail drawing
<img width="437.25" height="571.5" alt="image" src="https://github.com/user-attachments/assets/6403057e-995c-496f-a12b-ead7a754b630" />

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
| 8    | Bearings           | 2        |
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
The files with all the parts of the hexapod are in this makerworld project : https://makerworld.com/fr/models/2695985-scorpius-github-project#profileId-2987952

The numbers of parts that are needed to build the complete hexapod are listed in tall of the BOMs