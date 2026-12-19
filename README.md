# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

## Light Detection (I2C)
The Light Detection (I2C) lab interfaces with the following:
* Pololu Gearmotor with Encoder - [Product Link](https://www.pololu.com/product/3675)
* OPT3001 Ambient Light Sensor - TI BP-BASSENSORSMKII BoosterPack - [Product Link](https://www.ti.com/tool/BP-BASSENSORSMKII)

## 1. Overview

This lab introduced students to the I2C communication protocol by interfacing with the OPT3001 Ambient Light Sensor. Students configured the EUSCI_B1 module for I2C, completed a driver for the sensor, and used the measured lux to control the speed of the DC motors.

## 2. Components Used

- 1 MSP432 LaunchPad
- 1 USB-A to Micro-USB Cable
- 1 TI-RSLK MAX Chassis
- 1 BP-BASSENSORSMKII BoosterPack
- 1 Flashlight

## 3. Pre-Lab Questions

### 1. What is lux? What formula is used to calculate the lux measured by the OPT3001 Ambient Light Sensor?

Lux is the unit used to measure illuminance, or how much visible light lands on a surface. One lux is equal to one lumen per square meter. The OPT3001 uses the following formula:

```
lux = 0.01 × 2^E[3:0] × R[11:0]
```

E[3:0] is the 4-bit exponent, and R[11:0] is the 12-bit fractional result (mantissa). Both are found in the Result Register.

### 2. What possible I2C addresses can be used by the OPT3001 Ambient Light Sensor?

The address depends on which pin the ADDR pin is connected to:

| ADDR Pin Connection | I2C Address (Binary) | I2C Address (Hex) |
| --- | --- | --- |
| GND | 1000100 | 0x44 |
| VDD | 1000101 | 0x45 |
| SDA | 1000110 | 0x46 |
| SCL | 1000111 | 0x47 |

The sensor on the BoosterPack uses 0x44.

### 3. What is a struct in C? What can it be used for? Provide an example.

A struct is a user-defined data type that groups multiple variables, or members, under one name. The members can be of different types. It is useful for keeping related data together, such as the exponent and result read from the light sensor in this lab.

```c
#include <stdio.h>

struct Point
{
    int x;
    int y;
};

int main()
{
    struct Point my_point = {5, 10};

    printf("x: %d\n", my_point.x);
    printf("y: %d\n", my_point.y);

    return 0;
}
```

Output:

```
x: 5
y: 10
```

## 4. Analysis and Results

The maximum value measured with a flashlight held to the sensor was 26,777.6 lux, with an exponent of 10 and a mantissa of 2615. This matches the formula from the pre-lab: 0.01 × 2^10 × 2615 = 26,777.6.

### Motor Speed Algorithm

The Controller_1 function compares the measured lux to four set levels, and selects the motor speed accordingly. It is called at a rate of 1 kHz by Timer A1, while the sensor is sampled about every 100 ms in the main loop.

| Lux | Duty Cycle | PWM Counts (out of 15000) |
| --- | --- | --- |
| Below 1000 | 0% (stopped) | 0 |
| 1000 to below 3000 | 25% | 3750 |
| 3000 to below 7000 | 40% | 6000 |
| 7000 to below 15000 | 55% | 8250 |
| 15000 and above | 70% (maximum) | 10500 |

The levels were chosen based on the maximum measured value, so that the top speed could be reached without pressing the flashlight against the sensor. The duty cycle never goes above 70%.

## 5. Post-Lab Questions

### 1. What would happen to the shape of the SCL and SDA signals if the values of the pull-up resistors were significantly increased?

The rising edges would become slower and more curved, similar to a capacitor charging. This is because the pull-up resistor and the bus capacitance form an RC circuit, so a larger resistance takes longer to pull the line high. The falling edges would remain sharp, as the devices actively pull the line low. If the resistance is too large, the signals may not reach a valid logic high in time, which would lead to communication errors.

### 2. How can multiple peripheral devices use the same I2C bus? How does the main I2C controller know when to transmit or receive data from the peripheral device?

Each device on the bus has its own unique address. The controller sends a START condition followed by the 7-bit address, and only the device with the matching address responds with an ACK. The lines are also open-drain, so devices can share them without causing a short.

The controller itself decides the direction using the R/W bit sent after the address. A '0' means the controller will transmit data, while a '1' means it will receive data. The ACK or NACK after each byte then tells the transmitting side whether to continue.

### 3. What are some advantages and disadvantages of using I2C?

**Advantages:**

- Only two wires, SCL and SDA, are needed
- Multiple devices can share the same bus using addresses
- ACK and NACK bits confirm whether each byte was received

**Disadvantages:**

- Slower than SPI in most cases
- Half-duplex, so data cannot be sent and received at the same time
- Pull-up resistors are required, and bus capacitance limits the speed and length of the wires

### 4. What was your measured SCL clock frequency? Is this value higher or lower than the expected SCL frequency? If there is a discrepancy, explain why.

The SCL frequency was not measured, as noted in section 7. The expected value is 400 kHz, which comes from dividing the 12 MHz SMCLK by 30.

A measured value would likely be slightly lower, as the pull-up resistors need time to charge the bus capacitance on each rising edge. The EUSCI_B1 module waits for SCL to actually go high before timing the high period, which makes each clock cycle a little longer.

## 6. Demonstration

- [Light Detection Demo](https://youtu.be/uONt7FnZQxM?is=j_i8_XYUr14i7fsg) - Shows the motor speed increasing as the flashlight is brought closer to the sensor, and the motors stopping when the light is moved away.

## 7. Known Issues or Limitations

The main issue encountered was a build error for an unresolved symbol. This had been caused by a misspelled function name, "Mutiple" instead of "Multiple", when calling EUSCI_B1_I2C_Send_Multiple_Bytes. The lesson learned from this had been to read the full list of errors, as the one at the bottom named the exact function at fault.

The oscilloscope readings were not obtainable due to time and illness issues.

Another limitation is that the motor speed changes in four set steps, rather than in one smooth ramp. The lux levels may also need to be adjusted depending on the flashlight and the lighting of the room.

## 8. References

1. ece528L_fall26_lab5_light_detection.pdf
2. MSP432P4xx SimpleLink Microcontrollers Technical Reference Manual
3. OPT3001 Ambient Light Sensor Datasheet - https://www.ti.com/lit/gpn/OPT3001