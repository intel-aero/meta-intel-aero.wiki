This page provides ways to access and details of register map for the various IP blocks inside the FPGA found on the Aero1 platform. The peripheral controllers inside the FPGA include I2C, UART, PWM, GPIO and ADC.

FPGA block sits on SPI bus 1 with Chip Select 1 and is accessible using the `spidev` interface. A [sample application](https://github.com/intel-aero/meta-intel-aero/wiki/Sample-Application-to-talk-to-Devices-using-the-spidev-interface) has been provided to illustrate the communication to the FPGA over the spidev interface.

Detailed Register Map has been given below.

Here are some examples on modifying some of the IP blocks in the FPGA:

### PWM Configuration
There are 2-byte frequency registers to configure each PWM output.
Register value = 25MHz/Desired PWM frequency,

To set PWM0, for instance, to a frequency of 500Hz (2 ms) and 50% Duty Cycle (1 ms),
the frequency register should be set to a value of,
25,000,000/500 = 50,000 which is 0xC350. 

The application can be used to configure this, as follows,

`# spi_xfer -b 1 -c 1 -d 5097 -w 2`

`# spi_xfer -b 1 -c 1 -d C398 -w 2`

### UART
The Baud rate for the UART transmission is calculated in a similar way. 
For a baud rate of 115200 (default), 
Baud Rate Value = 25,000,000/115200 = 217 which is 0x00D9 and so here are the commands for a Write and a Read,

`# spi_xfer -b 1 -c 1 -d D98D -w 2`

`# spi_xfer -b 1 -c 1 -d 008E -w 2`

Writing value to transmit,

`# spi_xfer -b 1 -c 1 -d 558F -w 2`

Wait for operation to complete, which is reading the status register to make sure BUSY is low before moving on,

`# spi_xfer -b 1 -c 1 -d 0C -w 2` (bit 1 is BUSY bit)

For reading, commands to make sure RX_DAT_RDY is High before reading are,

`# spi_xfer -b 1 -c 1 -d 0C -w 2` (bit 0 is RX_DAT_RDY bit)

`# spi_xfer -b 1 -c 1 -d 10 -w 2`

### I2C
An example of an I2C Write operation is given below. I2C transactions involve more steps and are detailed below in steps,

#### I2C Write
Setting the I2C clock frequency to say 400KHz

Register value would be 25,000,000/400,000 = 62 which is 0x3E.

`# spi_xfer -b 1 -c 1 -d 3E91 -w 2`

`# spi_xfer -b 1 -c 1 -d 0092 -w 2`

Trigger an I2C START operation

`# spi_xfer -b 1 -c 1 -d 408C -w 2`

Check if start operation is complete

`# spi_xfer -b 1 -c 1 -d 0C -w 2`

Once the I2C busy bit is cleared, send the Write operation (e.g. value of 0x55)

`# spi_xfer -b 1 -c 1 -d 5593 -w 2`

Once the busy bit is cleared, send the I2C STOP

`# spi_xfer -b 1 -c 1 -d 208C -w 2`

### Register Map

Addr(Hex)|Addr(Dec)|Regsiter Name|Reg. Type|Bit7|Bit6|Bit5|Bit4|Bit3|Bit2|Bit1|Bit0
---|---|---|---|---|---|---|---|---|---|---|---
00 | 00 | FPGA_REV_L | R |TBD | | | | | | | | |
01 | 01 | FPGA_REV_H | R |TBD | | | | | | | | |
02 | 02 | ADC0_REG_L | R | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0
03 | 03 | ADC0_REG_H | R | 0 | 0 | 0 | 0 | D11 | D10 | D9 | D8
04 | 04 | ADC1_REG_L | R | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0
05 | 06 | ADC1_REG_H | R | 0 | 0 | 0 | 0 | D11 | D10 | D9 | D8
04 | 04 | ADC1_REG_L | R | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0
05 | 06 | ADC1_REG_H | R | 0 | 0 | 0 | 0 | D11 | D10 | D9 | D8
06 | 06 | ADC2_REG_L | R | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0
07 | 07 | ADC2_REG_H | R | 0 | 0 | 0 | 0 | D11 | D10 | D9 | D8
08 | 08 | ADC3_REG_L | R | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0
09 | 09 | ADC3_REG_H | R | 0 | 0 | 0 | 0 | D11 | D10 | D9 | D8
0A | 10 | ADC4_REG_L | R | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0
0B | 11 | ADC4_REG_H | R | 0 | 0 | 0 | 0 | D11 | D10 | D9 | D8
0C | 12 | STS_REG | R/W | ADC ON | I2C START | I2C STOP | I2C READ | I2C BUSY | I2C ACK | UART BUSY | UART RX_DAT RDY
0D | 13 | UART_BAUD_L | R/W
0E | 14 | UART_BAUD_H
0F | 15 | UART_TX_REG | W | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0
10 | 16 | UART_RX_REG | R | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0
11 | 17 | I2C_CLOCK_REG_L
12 | 18 | I2C_CLOCK_REG_H
13 | 19 | I2C_TX_REG | R/W | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0
14 | 20 | I2C_RX_REG | W | D7 | D6 | D5 | D4 | D3 | D2 | D1 | D0
15 | 21 | PWM_CTRL_L | RW | PWM7 ON | PWM6 ON | PWM5 ON | PWM4 ON | PWM3 ON | PWM2 ON | PWM1 ON | PWM0 ON
16 | 22 | PWM_CTRL_H | RW | GLOBAL PWM ON | 0 | 0 | 0 | PWM11 ON | PWM10 ON | PWM9 ON | PWM8 ON
17 | 23 | PWM0_FREQ_L | RW
18 | 24 | PWM0_FREQ_H | RW
19 | 25 | PWM1_FREQ_L | RW
1A | 26 | PWM1_FREQ_H | RW
1B | 27 | PWM2_FREQ_L | RW
1C | 28 | PWM2_FREQ_H | RW
1D | 29 | PWM3_FREQ_L | RW
1E | 30 | PWM3_FREQ_H | RW
1F | 31 | PWM4_FREQ_L | RW
20 | 32 | PWM4_FREQ_H | RW
21 | 33 | PWM5_FREQ_L | RW
22 | 34 | PWM5_FREQ_H | RW
23 | 35 | PWM6_FREQ_L | RW
24 | 36 | PWM6_FREQ_H | RW
25 | 37 | PWM7_FREQ_L | RW
26 | 38 | PWM7_FREQ_H | RW
27 | 39 | PWM8_FREQ_L | RW
28 | 40 | PWM8_FREQ_H | RW
29 | 41 | PWM9_FREQ_L | RW
2A | 42 | PWM9_FREQ_H | RW
2B | 43 | PWM10_FREQ_L | RW
2C | 44 | PWM10_FREQ_H | RW
2D | 45 | PWM11_FREQ_L | RW
2E | 46 | PWM11_FREQ_H | RW
2F | 47 | PWM12_FREQ_L | RW
30 | 48 | PWM12_FREQ_H | RW
31 | 49 | PWM0_DUTY_L | RW
32 | 50 | PWM0_ | DUTY_H | RW
33 | 51 | PWM1_ | DUTY | _L | RW
34 | 52 | PWM1_ | DUTY_H | RW
35 | 53 | PWM2_ | DUTY | _L | RW
36 | 54 | PWM2_ | DUTY_H | RW
37 | 55 | PWM3_ | DUTY | _L | RW38 | 56 | PWM3_ | DUTY_H | RW
39 | 57 | PWM4_ | DUTY | _L | RW
3A | 58 | PWM4_ | DUTY_H | RW
3B | 59 | PWM5_ | DUTY | _L | RW
3C | 60 | PWM5_ | DUTY_H | RW
3D | 61 | PWM6_ | DUTY | _L | RW
3E | 62 | PWM6_ | DUTY_H | RW
3F | 63 | PWM7_ | DUTY | _L | RW
40 | 64 | PWM7_ | DUTY_H | RW
41 | 65 | PWM8_ | DUTY | _L | RW
42 | 66 | PWM8_ | DUTY_H | RW
43 | 67 | PWM9_ | DUTY | _L | RW
44 | 68 | PWM9_ | DUTY_H | RW
45 | 69 | PWM10_DUTY_L | RW
46 | 70 | PWM10_DUTY_H | RW
47 | 71 | PWM11_DUTY_L | RW
48 | 72 | PWM11_DUTY_H | RW
49 | 73 | GPIO_REG | R/W | i/p | i/p | i/p | i/p | o/p | o/p | o/p | o/p
