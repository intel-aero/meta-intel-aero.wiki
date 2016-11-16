One BMI160 IMU sensor is available in SPI3 CS0 and can be accessed as spidev: /dev/spidev3.0

In order to create an application to use this sensor users can follow the kernel documentation to use spidev from userspace [spidev_fdx](https://git.kernel.org/cgit/linux/kernel/git/stable/linux-stable.git/tree/Documentation/spi/spidev_fdx.c?id=refs/tags/v4.4.32)