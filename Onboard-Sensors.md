_This page contains information about sensors available on Intel Aero._

# Inertial Measurement Unit (IMU) Sensor:
Intel Aero compute board comes with [BMI 160 sensor](http://www.mouser.com/ds/2/783/BST-BMI160-DS000-07-786474.pdf). This sensor is connected to Atom SoC via _SPI interface_ on bus 3 (SPI3) chip select 0 (CS0). It can be accessed via spidev as `/dev/spidev3.0`

## Sample app to access BMI 160:
* Sample app to access this sensor via spidev can be cloned from [https://github.com/icpda/sample_apps](https://github.com/icpda/sample_apps).

        git clone https://github.com/icpda/sample_apps.git

* Copy the `sample_apps` folder on Intel Aero board via USB flash drive.
* Change directory to sample_apps folder on Intel Aero console and compile the code:

        cd sample_apps
        make spi

* Sample app binary for Spi transfer `spitr` will be located in folder `sample_apps/spi_tools`.
* An example to communicate with BMI 160 is shown below:

        ./spitr -b 3 -c 0 -d 0x80 -w 2
where,

    * -b is for spi bus
    * -c is for chip select
    * -d is the data value
    * -w is for number of words
         

_Note_:
Users can also follow [linux sample program](https://git.kernel.org/cgit/linux/kernel/git/stable/linux-stable.git/tree/Documentation/spi/spidev_fdx.c?id=refs/tags/v4.4.32) showing an example on how to use spidev interface.

# Magnetometer Sensor:
Intel Aero compute board comes with [BMM 150 sensor](http://www.mouser.com/ds/2/783/BST-BMM150-DS001-01-786480.pdf). This sensor is connected to Atom SoC via _I2C interface_ on bus 2 at slave address _0x12_. In order to communicate with this sensor, please use below linux i2c commands:

    i2cdetect -y -r 2
    i2cset -y 2 0x12 DATA-ADDRESS [VALUE] ... [MODE]
    i2cget -y 2 0x12 [DATA-ADDRESS [MODE]]

# Pressure Sensor:
Intel Aero compute board comes with [MS5611 pressure sensor](http://www.te.com/usa-en/product-CAT-BLPS0036.html). This sensor is connected to Atom SoC via _I2C2 interface_ on bus 2 at slave address _0x76_. In order to communicate with this sensor, please use below linux i2c commands:

    i2cset -y 2 0x76 DATA-ADDRESS [VALUE] ... [MODE]
    i2cget -y 2 0x76 [DATA-ADDRESS [MODE]]


