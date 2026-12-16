# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## Reflectance Sensor Lab
The Reflectance Sensor lab interfaces with the following:

* User LEDs of the TI MSP432 LaunchPad
* 8-Channel QTRX Sensor Array - [Product Link](https://www.pololu.com/product/3672)


## Pre-Lab Assignment

**Name:** Ryan Fuentes

### 1. What does a reflectance sensor consist of? How many sensors are on the QTRX array? What is its operating voltage?

Each reflectance sensor is made of an infrared (IR) emitter LED paired with a phototransistor. The phototransistor responds to how much of the emitter's light bounces back off the surface underneath it. The QTRX Reflectance Sensor Array has **8** of these sensors, and its operating voltage is **2.9 V to 5.5 V**.

### 2. Which control pins enable the reflectance sensors? What is their default value? Pin names and numbers?

The **CTRL EVEN** pin controls the even-numbered emitters and the **CTRL ODD** pin controls the odd-numbered emitters. Both are pulled up to logic high by default, so all of the emitters are on after powering on the sensor array. Driving a CTRL pin low turns its emitters off.

| Control Pin Name | MSP432 LaunchPad Pin |
| ---------------- | -------------------- |
| CTRL EVEN        | P5.3                 |
| CTRL ODD         | P9.2                 |

### 3. P5_0_and_P9_7_Init

```c
void P5_0_and_P9_7_Init(void)
{
    // P5.0 as GPIO output
    P5->SEL0 &= ~0x01;
    P5->SEL1 &= ~0x01;
    P5->DIR |= 0x01;

    // P9.7 as GPIO output
    P9->SEL0 &= ~0x80;
    P9->SEL1 &= ~0x80;
    P9->DIR |= 0x80;

    // start both pins at 0
    P5->OUT &= ~0x01;
    P9->OUT &= ~0x80;
}
```

### 4. Print_Binary

The full program is saved as `print_binary.c` in this repository.

```c
void Print_Binary(uint8_t value_to_convert)
{
    // if the value is 0, just print all zeros and leave
    if (value_to_convert == 0)
    {
        printf("Binary: 0000_0000\n");
        return;
    }

    printf("Binary: ");

    // go from bit 7 down to bit 0
    for (int bit = 7; bit >= 0; bit--)
    {
        printf("%d", (value_to_convert >> bit) & 1);

        // underscore after the 4th bit
        if (bit == 4)
        {
            printf("_");
        }
    }

    printf("\n");
}
```

Output:

```
Decimal: 170
Binary: 1010_1010
```

**References:** None used.


## Overview

This lab uses the 8-Channel QTRX Reflectance Sensor Array on the TI-RSLK MAX chassis with the MSP432 LaunchPad. I wrote a small GPIO driver (`Reflectance_Sensor_Init` and `Reflectance_Sensor_Read`) that sets up the sensor pins and reads all 8 sensors at once. I also wrote `Print_Binary` to show the sensor value on the serial terminal, and `Detect_Line_Position` to turn the reading into an RGB LED color for each line maze situation (center, slightly left/right, far left/right, left turn, right turn, T-intersection, dead end).

## Components Used

* TI MSP432P401R LaunchPad
* USB-A to Micro-USB cable
* TI-RSLK MAX chassis (Pololu)
* 8-Channel QTRX Sensor Array (Pololu)
* 3/4" black tape on white paper (for the line maze)
* Code Composer Studio (serial terminal at 115200 baud)

## Analysis and Results

The sensor reads `1` for black and `0` for white. `Detect_Line_Position` uses a switch-case on the value and sets the LEDs as shown below.

| Line Maze Possibility      | Sensor Value | LED 1 | RGB LED  |
| -------------------------- | ------------ | ----- | -------- |
| Center                     | 0001_1000b   | Off   | Green    |
| Slightly Left from Center  | 0001_1100b   | Off   | Yellow   |
| Slightly Right from Center | 0011_1000b   | Off   | Pink     |
| Far Left from Center       | 0000_0001b   | Off   | White    |
| Far Right from Center      | 1000_0000b   | Off   | Sky Blue |
| Left Turn                  | 1111_1000b   | On    | White    |
| Right Turn                 | 0001_1111b   | On    | Sky Blue |
| T-Intersection             | 1111_1111b   | Off   | Blue     |
| Dead End                   | 0000_0000b   | Off   | Red      |
| Default (anything else)    | ---          | Off   | Off      |

Example serial terminal output (far left from center):

```
Line Sensor: 0000_0001
Line Sensor: 0000_0001
Line Sensor: 0000_0001
```

<!-- Add your own screenshots here, for example:
![Serial terminal output](images/terminal_output.png)
![Robot on the T-intersection](images/t_intersection.jpg)
-->

## Known Issues or Limitations

* The readings depend on the tape and paper. Glossy paper or the robot sitting too high above the surface can change the values.
* `Detect_Line_Position` only matches the exact values in the table above. Any other reading (like a line that is a bit off) turns both LEDs off.
* The sensor array needs the chassis power button on (it gets its 5V from there), otherwise the readings won't make sense.

## Author Contribution

I did this lab by myself (Ryan Fuentes), including the code, testing, and this README.

## References

* [8-Channel QTRX Sensor Array for Romi/TI-RSLK MAX (Pololu)](https://www.pololu.com/product/3672)
* MSP432P401R SimpleLink Microcontroller LaunchPad Development Kit User's Guide
* MSP432P401R Datasheet
* MSP432P4xx SimpleLink Microcontrollers Technical Reference Manual
* Robot Systems Learning Kit (TI-RSLK) User Guide
* ECE 528/L Lab 2 (Reflectance Sensor) handout