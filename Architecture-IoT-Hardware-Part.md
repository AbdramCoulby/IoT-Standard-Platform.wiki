# Hardware Part of IoT Architecture

In this section we will present in more detail all the hardware components necessary for the proper functioning of our IoT platform.

We'll find the following components : 
*  *Microcontrollers (Arduino UNO & Arduino MKR1000)*
*  *An ESP8266 WiFi module that will be associated with 
the Arduino Uno board to ensure good connectivity*
*  *Temperature sensors*
*  *A voltage regulator*
*  *Actuators*
*  *A Raspberry Pi 3 which will be our central node*

![*Plateforme IoT*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Architecture/Images/structure.png "Plateforme IoT")

## Microcontrollers (Arduino UNO & Arduino MKR1000)

A microcontroller is an integrated circuit that brings together the essential elements of a computer: processor, memories (read-only memory for the program, RAM for the data), peripheral devices and input-output interfaces. Microcontrollers are characterized by a higher degree of integration, lower power consumption, lower operating speed and lower cost compared to the versatile microprocessors used in personal computers.

![*Arduino Boards*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Architecture/Images/microcontrolers.png "Arduino Boards")

*  *Arduino boards technical specifications* :

| Specifications   |      Arduino Uno      |  Ardiono MKR1000 |
|------------------|:-------------:|------:|
| Controllor       | ATmega328 | SAMD21 Cortex-M0+ |
| Supply voltage   |   7-12 V   | 5 V |
| Digital Inputs / Outputs | 14 | 8 |
| Analog Inputs / Outputs | 6 inputs | 7 inputs - 1 output |
| Flash memory | 32 KB | 256 KB |
| SRAM | 2 KB | 32 KB |
| EEPROM memory | 1 KB | No EEPROM |
| Clock frequency | 16 Mhz | 48 Mhz |
| Clock frequency | No built-in wifi | IEEE 802.11 b/g/n |

SRAM is the RAM of the component. the EEPROM is a ROM and is able to store information even when the card is no longer powered. Flash memory is used to store the program that is downloaded to the microcontroller.

## An ESP8266 WiFi module

Since the Arduino Uno board does not contain a wi-integrated module and we will need to connect it to the internet, we will connect it with the WiFi module ESP8266.

![*ESP8266-01*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Architecture/Images/esp8266.png "ESP8266-01")

## Temperature sensors

To detect the temperature of the surroundings where our connected objects will be placed, we will use LM35 temperature sensors.

![*LM35*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Architecture/Images/lm35.png "LM35")

## Actuators

As actuators we opted for LEDs (light-emitting diode) that will light according to the rules we will define (a green and a red) and an alarm TMB12A05.

![*Actuators*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Architecture/Images/actuators.png "Actuators")

## Raspberry Pi 3

The Raspberry Pi is a single-card nano-computer that allows the execution of several variants of the GNU / Linux free operating system and compatible software. It is supplied bare (motherboard alone, without case, power supply, keyboard, mouse or screen) in order to reduce costs and allow the use of recovery equipment.
The Raspberry Pi 3 contains among other things a 1.2GHz 64-bit quad-core ARMv8 processor, an integrated 802.11n WiFi module, Bluetooth 4.1 and a low energy Bluetooth (BLE Bluetooth Low Energy), 1 GB of RAM and 4 USB ports . The operating system used in our project (and which we must install / configure before starting our project [8]) is the Raspbian.
It is in the Raspberry that we will install our local server which we will discuss the nature and the functions thereafter.

![*Raspberru Pi 3*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Architecture/Images/raspberry.png "Raspberru Pi 3")

## A voltage regulator

To connect the ESP8266 Wi-Fi module to the Arduino Uno, it is necessary to use a voltage regulator that will transform the supply voltage (5V) to 3.3V. A voltage regulator is an element that makes it possible to stabilize a voltage at a well-defined value, which is necessary for electronic assemblies that need a voltage that does not fluctuate, if only slightly.

![*AMS1117*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Architecture/Images/ams1117.png "AMS1117")

Below is a table that compares the nodes studied and an Iphone 6 to illustrate their capabilities and performance.

| Characteristics  |      Arduino Uno      |  Ardiono MKR1000 | Raspberry Pi 3 | Iphone 6 |
|------------------|:---------------------:|:----------------:|:--------------:|-------------:|
| RAM              |          2 KB         |       32 KB      |   1 GB         |      1 GB    |
| CPU              |   ATmega328P with 16 MHz (8-bit architecture) | SAMD21 Cortex-M0+ with 48 MHz (32-bit architecture) | Quad-core ARM cortex-A53 with 1.2 GHz (64-bit architecture) |  Dual-core ARM v8-A with 1.4 GHz (64-bit architecture) |




##  Assembly of objects

For these prototypes, the different components are connected through an experiment board (the ports in the upper and lower ends have the same voltage horizontally and in the middle parts of the board, the ports have the same voltage vertically).
Resistors of 220Ω have been used to prevent the lamps from boiling over so they do not burn and a 10μF capacitor in the first circuit to stabilize the voltages and currents circulating throughout the circuit.

![*Arduino-based Object Mount (Uno Left) and (MKR1000 Right)*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Architecture/Images/montage_architecture.png "Arduino-based Object Mount")

