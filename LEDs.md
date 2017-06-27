
Intel Aero compute board has LEDs that can be controlled via GPIO Sysfs interface.

# Tricolor LED:
This LED is located on the top view of [Aero compute board](https://software.intel.com/sites/default/files/managed/25/d5/Intel-Aero-Compute-Board-Getting-Started.pdf). It can be configured as:

## Red
The GPIO number for red LED is **437**. Use below commands on [Intel Aero console](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#how-to-get-to-a-console) to turn this LED on:

    echo 437 > /sys/class/gpio/export
    echo out > /sys/class/gpio/gpio437/direction
    echo 1 > /sys/class/gpio/gpio437/value

To turn it off:

    echo 0 > /sys/class/gpio/gpio437/value
    echo 437 > /sys/class/gpio/unexport

## Green
The GPIO number for green LED is **397**. Use below commands on [Intel Aero console](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#how-to-get-to-a-console) to turn this LED on:

    echo 341 > /sys/class/gpio/export
    echo out > /sys/class/gpio/gpio397/direction
    echo 1 > /sys/class/gpio/gpio397/value

To turn it off:

    echo 0 > /sys/class/gpio/gpio397/value
    echo 341 > /sys/class/gpio/unexport

## Blue
The GPIO number for blue LED is **403**. Use below commands on [Intel Aero console](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#how-to-get-to-a-console) to turn this LED on:

    echo 347 > /sys/class/gpio/export
    echo out > /sys/class/gpio/gpio403/direction
    echo 1 > /sys/class/gpio/gpio403/value

To turn it off:

    echo 0 > /sys/class/gpio/gpio403/value
    echo 347 > /sys/class/gpio/unexport

# Orange LED:
This LED is located on the bottom view of [Aero compute board](https://software.intel.com/sites/default/files/managed/25/d5/Intel-Aero-Compute-Board-Getting-Started.pdf). 

The GPIO number for orange LED is **507**. Use below commands on [Intel Aero console](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart-Guide#how-to-get-to-a-console) to turn this LED on:

    echo 507 > /sys/class/gpio/export
    echo out > /sys/class/gpio/gpio507/direction
    echo 1 > /sys/class/gpio/gpio507/value

To turn it off:

    echo 0 > /sys/class/gpio/gpio507/value
    echo 507 > /sys/class/gpio/unexport

# Sample script to toggle the LEDs:

    #!/bin/sh

    gpios="437 397 403 507"

    for i in $gpios; do
      echo $i > /sys/class/gpio/export
      echo out > /sys/class/gpio/gpio$i/direction
      echo 1 > /sys/class/gpio/gpio$i/value
      sleep 1
      echo 0 > /sys/class/gpio/gpio$i/value
      sleep 1
      echo $i > /sys/class/gpio/unexport
    done

# ESC LED
There are two LEDs located under each ESC, however, these cannot be controlled. When they are blinking, this means the flight controller is operational. During update to either the flight controller or FPGA these LEDs will stop blinking.
