_This page contains information about the **spi_xfer** Sample App available on Intel Aero._

Intel Aero Compute board (Aero1) has the following devices which can be accessed as spidev devices from the SoC:

* Inertial Measurement Unit (IMU) Sensor
* On-board FPGA
* Controller Area Network (CAN)

Aero BSP Releases contain an application **spi_xfer** under `/usr/bin/` folder on the Aero platform, which can be used at the shell command prompt as illustrated by the following example:

`    # spi_xfer -b 3 -c 0 -d 0x80 -w 2`

where,

    * -b is for spi bus
    * -c is for chip select
    * -d is the data value
    * -w is for number of words
         
The sample code for this application `spi_xfer.c` can also be found under `/usr/share/` folder to give an idea to the user on how to talk over the spidev interface. 

_Note_:
Users can also follow [linux sample program](https://git.kernel.org/cgit/linux/kernel/git/stable/linux-stable.git/tree/Documentation/spi/spidev_fdx.c?id=refs/tags/v4.4.32) showing an example on how to use spidev interface.
