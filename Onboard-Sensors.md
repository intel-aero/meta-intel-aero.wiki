_This page contains information about sensors available on Intel Aero._

## Inertial Measurement Unit (IMU) Sensor:
Intel Aero compute board includes [BMI 160 sensor](http://www.mouser.com/ds/2/783/BST-BMI160-DS000-07-786474.pdf). This sensor is connected to Atom SoC via _SPI interface_ on bus 3 (SPI3) chip select 0 (CS0). It can be accessed via spidev as `/dev/spidev3.0`

### Sample app to access BMI 160:

* An example to communicate with BMI 160 is shown below:

        root@intel-aero~# spi_xfer -b 3 -c 0 -d 0x80 -w 2
where,

    * -b is for spi bus
    * -c is for chip select
    * -d is the data value
    * -w is for number of words
         

_Note_:
Users can also follow [linux sample program](https://git.kernel.org/cgit/linux/kernel/git/stable/linux-stable.git/tree/Documentation/spi/spidev_fdx.c?id=refs/tags/v4.4.32) showing an example on how to use spidev interface.

## Magnetometer Sensor:
Intel Aero compute board includes [BMM 150 sensor](http://www.mouser.com/ds/2/783/BST-BMM150-DS001-01-786480.pdf). This sensor is connected to Atom SoC via _I2C interface_ on bus 2 at slave address _0x12_. In order to communicate with this sensor, please use below linux i2c commands:

    root@intel-aero~# i2cdetect -y -r 2
    root@intel-aero~# i2cset -y 2 0x12 DATA-ADDRESS [VALUE] ... [MODE]
    root@intel-aero~# i2cget -y 2 0x12 [DATA-ADDRESS [MODE]]

## Pressure Sensor:
Intel Aero compute board includes [MS5611 pressure sensor](http://www.te.com/usa-en/product-CAT-BLPS0036.html). This sensor is connected to Atom SoC via _I2C interface_ on bus 2 at slave address _0x76_. In order to communicate with this sensor, please use below linux i2c commands:

    root@intel-aero~# i2cset -y 2 0x76 DATA-ADDRESS [VALUE] ... [MODE]
    root@intel-aero~# i2cget -y 2 0x76 [DATA-ADDRESS [MODE]]

## CAN Controller
Intel Aero compute board includes [MCP2515 CAN controller](http://ww1.microchip.com/downloads/en/DeviceDoc/21801G.pdf). This sensor is connected to Atom SoC via _SPI interface_ on bus 1 (SPI1) chip select 0 (CS0). It can be accessed via spidev as `/dev/spidev1.0`

### Sample app to access MCP2515 controller:

* An example to communicate with MCP2515 is shown below:

        root@intel-aero~# spi_xfer -b 1 -c 0 -d 0x8E -w 2
where,

    * -b is for spi bus
    * -c is for chip select
    * -d is the data value
    * -w is for number of words

