# Overview

In this page, you'll see how everything wires together, from the Raspberry Pi 5 to each servomotor. You'll find a list of the components with links of the shop where they were bought. Some specifications were also added for each component.

## Table of content

[Electrical circuit and main components](https://github.com/AraaRobot/ScorpiUS/wiki/Electrical#electrical-circuit-and-main-components)

[Other components](https://github.com/AraaRobot/ScorpiUS/wiki/Electrical#other-components)

[Important notes](https://github.com/AraaRobot/ScorpiUS/wiki/Electrical#important-notes)


## Electrical circuit and main components

<img width="600" height="400" alt="image" src="https://github.com/user-attachments/assets/8c6e1aaf-2ec0-4852-ae8a-d981003425ba" />


1. DC-DC buck converter 5V / 10A
    * A custom cable was made from an old USB-A to USB-C. It connects the buck to the Raspberry Pi 5, acting as a source.

    [Buy from AliExpress](https://www.aliexpress.com/item/1005008964969522.html?spm=a2g0o.order_list.order_list_main.10.5b401802HcON0W)

2. Raspberry Pi 5
    * The power comes from the USB-C cable. It allows for the power protection of the Pi to be active (reverse voltage, overcurrent, overvoltage, etc...) without need to add our own. The only downside is that the Pi doesn't recognize the buck as a certified source, so it won't draw all its usual current. However, the limited current is enough for our project.

    * The one we used had 8 GB of RAM

    [Buy from PiShop Canada](https://www.pishop.ca/product/raspberry-pi-5-8gb/)
3. Arduino Mega2560
    * UART communication is used between the Pi and the Arduino via the USB cable. It also receive power from it to simplify connections.

    [Buy from Amazon](https://www.amazon.ca/-/fr/Arduino-Mega-2560-REV3-A000067/dp/B0046AMGW0?__mk_fr_CA=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=YXJ3Q39MGK9I&dib=eyJ2IjoiMSJ9.mz1D_mMr7EDgH2SXGDwsrS0T4jex4QPkJFeAY69Z5F1TsGgjyCXDSbnwji7nzrkPnSJuVBfmdGTDAZEYS_kDJAera7h_1zVIIoZjI4N0qBrjW23L62vhYBLNdN3F-tJcIKy5aM6Z79ULv8LuP6A4rLjUw20GVQfY4aqyPifn1NShrSTLcqSc9G9Zt0BUzHefDESVWjBE3DNOWAfoNy1XYscK_H8eQ8SlXunjx8G_MCFwMVwqp4hQQXngCH23u5tjRj8Dg7ULVYWB6a_3w3HqRdSTxyCdOVbKmrqQEKbLD-I.9wWyezRGvuD6jnyWK5_Va3HRjFNJj9MdCX-awWcP9No&dib_tag=se&keywords=arduino+mega2560&qid=1776475834&sprefix=arduino+mega2560%2Caps%2C134&sr=8-6)
4. DC-DC buck converter 6V / 20A
    * The buck is actually connected to the driver modules, but it has a direct connection to the servos inside the PCB, hence the simplification in the schematic
    * Can only withstand 6 servos at once due to high current on motor startup (15 A)

    [Buy from AliExpress](https://www.aliexpress.com/item/1005004894829745.html)

5. Servomotor driver modules PCA9685
    * The PCA9685 chip is powered via the 5V pin of the Arduino
    * The drivers and Arduino are connected in daisy-chain for functionality of the I2C bus
    * Each driver is connected to its corresponding servomotors via PWM. Pins 0-1 are leg F and D, pins 4-5 are legs A and C, pins 8-9 are leg B and E and the tail is on pin 12. Don't hesitate to change the order, just remember to change it in the code !

    [Buy from Amazon](https://www.amazon.ca/-/fr/dp/B07Z8R2YB9?ref=ppx_yo2ov_dt_b_fed_asin_title)

    [Datasheet](https://github.com/user-attachments/files/26846031/PCA9685.pdf)

    [Adafruit tutorial](https://cdn-learn.adafruit.com/downloads/pdf/16-channel-pwm-servo-driver.pdf)

## Other components:

### Servomotor MG996R

Servomotors used in our project, if you intend to either size them down or up, make sure they are still strong enough to lift the whole body and that they don't consume more current than the bucks can give. It'll save you a ton of debugging and headaches.

[Datasheet](https://github.com/user-attachments/files/26846032/MG996R.pdf)

[Buy from PiShop](https://www.pishop.ca/product/mg996r-high-torque-servo/)

### Jack-to-wire terminal

Used between our power supply and the power rails of the robot.

[Buy from Amazon](https://www.amazon.ca/-/fr/gp/product/B07MQTCZBG?smid=A33YL1HODFD2CL&psc=1)

### Interruptor for servos power rail

This interruptor was added as a way to separate the servos and Raspberry Pi 5 power rail. If the servos had any problem, we could shut them down alone and keep the Pi running for logs and debug.

[Buy from Amazon](https://www.amazon.ca/-/fr/QTEATAK-interrupteurs-bascule-positions-encliquetables/dp/B07Y1GDRQG?__mk_fr_CA=%C3%85M%C3%85%C5%BD%C3%95%C3%91&crid=TDVXFIU8FFMM&dib=eyJ2IjoiMSJ9.viTTsLVGfq8z2eHRAjMk4P9kPn6A0aOUV4NFBwlfXqDstB3nIDPpZla_Ht2LfnDBNyg4AIsXFYf5z8eKq4DKzRcnpSGvEXpbNjh0EOgkZmf1_5RZbgxFG417ysLJ6a8IScr889oaYysNm2hEKdKIr6Amc3ajgVnQw1xIa8XX10On47I4JHfoAoJ-YysdBnqaeO-mtTGggPrzc0Jy5oecDWPgI0Qw6saVpD35v5nVA9-IecxnzWPb6UvAbJvuuqk3y2d-ivit-t1RVeLeLKk99P3LsmHNiHsyA2K-ugoW83M._YfecLKK-HM-PSykYU7FKKCtpz7XhQP81pRuZ7oMLEA&dib_tag=se&keywords=interruptor+switch&qid=1776475482&sprefix=interruptor+switch%2Caps%2C158&sr=8-21)

## Important notes

### Source

We were planning on using a LiPo 3S 5000 mAh 50C battery as a power source for our project. Due to lack of time, it couldn't be sized and ordered on time. We currently use a computer power supply (12V / 12A) as a source. If you plan on using one, be sure to test everything properly before as it hasn't been done yet. Everything should be ok, but better be careful than sorry !

### PCB

We recommend trying to make a custom PCB that regroups the microcontroller, the PCA9685 chip and the buck converters as a way to save even more space on the robot. It would also reduce the amount of wires. Although, be sure to know what you're doing beforehand and remember to add the appropriate protections.