## Circuit

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/8c6e1aaf-2ec0-4852-ae8a-d981003425ba" />


1. DC-DC buck converter 5V / 10A
    * A custom cable was made from an old USB-A to USB-C. It connects the buck to the Raspberry Pi 5, acting as a source. 
2. Raspberry Pi 5
    * The power comes from the USB-C cable. It allows for the power protection of the Pi to be active (reverse voltage, overcurrent, overvoltage, etc...) without need to add our own. The only downside is that the Pi doesn't recognize the buck as a certified source, so it won't draw all its usual current. However, the limited current is enough for our project.
3. Arduino Mega2560
    * UART communication is used between the Pi and the Arduino via the USB cable. It also receive power from it to simplify connections.
4. DC-DC buck converter 6V / 15A
    * The buck is actually connected to the driver modules , but it is a direct connection to the servos inside the PCB, hence the simplification in the schematic
5. Servomotor driver modules PCA9685
    * The PCA9685 chip is powered via the 5V pin of the Arduino
    * The drivers and the Arduino are connected in daisy-chain for functionality of the I2C bus