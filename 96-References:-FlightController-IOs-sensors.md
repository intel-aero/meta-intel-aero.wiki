# Flight Controller Block Diagram
![Aero Flight Controller](https://github.com/intel-aero/Documents/blob/master/doc_photos/fcm.png)

* The purpose of the illustration is to focus on the Aero Flight Controller connections.

* The "connectors" and components in this diagram are representational and do not necessarily reflect the actual location on the circuit board assembly. 

* Sizes are not to scale. The Aero Compute Board is larger than the Aero Flight Controller module. 

* All signals from the Aero Flight Controller (except the SDIO interface) are routed through the MAX10 FPGA to the IO Expansion connector.  The pin assignments can be found in the [Hardware Features and Usage](https://communities.intel.com/servlet/JiveServlet/download/453901-164636/Intel_Aero_Compute_Board_Hardware_Feature_Usage_v1.pdf) document.

* The pin functions from the Aero Flight Controller may vary according to the STM32's pinmux configuration. This diagram reflects the original assignment when the Aero Ready to Fly Drone first shipped and may change in the future.

* The Flight Controller hardware contains a CAN bus transceiver that is not shown in the block diagram because it cannot be used at the same time as USART1 (Motors) which is required by the Intel Aero Ready to Fly Drone.

_This page contains information about sensors available on Intel Aero._



# Inertial Measurement Unit (IMU), Pressure and Magnetometer Sensors
## Architecture
On top of the IMU you will have in the flight controller (Intel Aero FC or a third party FC), Intel Aero compute board includes [BMI 160 sensor](http://www.mouser.com/ds/2/783/BST-BMI160-DS000-07-786474.pdf). This sensor is connected to Atom SoC via _SPI interface_ on bus 3 (SPI3) chip select 0 (CS0). It can be accessed via spidev as `/dev/spidev3.0`.  There is also a magnetometer and a pressure sensor over i2c.

## Command to access the IMU Sensor

* An example to communicate with BMI 160 is shown below:

        root@intel-aero~# spi_xfer -b 3 -c 0 -d 0x80 -w 2
where,

    * -b is for spi bus
    * -c is for chip select
    * -d is the data value
    * -w is for number of words
         

_Note_:
Users can also follow [linux sample program](https://git.kernel.org/cgit/linux/kernel/git/stable/linux-stable.git/tree/Documentation/spi/spidev_fdx.c?id=refs/tags/v4.4.32) showing an example on how to use spidev interface.

## Command to access the Magnetometer Sensor
Intel Aero compute board includes [BMM 150 sensor](http://www.mouser.com/ds/2/783/BST-BMM150-DS001-01-786480.pdf). This sensor is connected to Atom SoC via _I2C interface_ on bus 2 at slave address _0x12_. In order to communicate with this sensor, please use below linux i2c commands:

    root@intel-aero~# i2cdetect -y -r 2
    root@intel-aero~# i2cset -y 2 0x12 DATA-ADDRESS [VALUE] ... [MODE]
    root@intel-aero~# i2cget -y 2 0x12 [DATA-ADDRESS [MODE]]

## Command to access the Pressure Sensor
Intel Aero compute board includes [MS5611 pressure sensor](http://www.te.com/usa-en/product-CAT-BLPS0036.html). This sensor is connected to Atom SoC via _I2C interface_ on bus 2 at slave address _0x76_. In order to communicate with this sensor, please use below linux i2c commands:

    root@intel-aero~# i2cset -y 2 0x76 DATA-ADDRESS [VALUE] ... [MODE]
    root@intel-aero~# i2cget -y 2 0x76 [DATA-ADDRESS [MODE]]



