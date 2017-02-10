The Intel Aero Compute Board includes a [MCP2515 CAN controller](http://ww1.microchip.com/downloads/en/DeviceDoc/21801G.pdf) and [MCP2562 CAN transceiver](http://ww1.microchip.com/downloads/en/DeviceDoc/20005167C.pdf).  The controller is connected to the Atom processor via the _SPI interface_ on bus 1 (SPI1) chip select 0 (CS0). It can be accessed via spidev as `/dev/spidev1.0`

### Sample command to access MCP2515 controller:

* An example to communicate with MCP2515 is shown below:

        root@intel-aero~# spi_xfer -b 1 -c 0 -d 0x8E -w 2
where,

    * -b is for spi bus
    * -c is for chip select
    * -d is the data value
    * -w is for number of words