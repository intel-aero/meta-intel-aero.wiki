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

