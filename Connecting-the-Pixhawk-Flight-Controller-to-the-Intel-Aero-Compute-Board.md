The Aero Compute Board can connect to a variety of sensors and controllers through its IO interfaces. A popular usage is to connect the Compute Board to a Pixhawk flight controller. This can be done using the Compute Board’s high-speed UART (HSUART). This application note provides the necessary instructions for connecting the hardware and configuring the software.

Though these instructions are specifically for the Pixhawk flight controller, any flight controller with a UART interface can be attached.

<img src="https://github.com/intel-aero/Documents/blob/master/doc_photos/pixhawk_aero.png?raw=true" width=50% />



### Software Configuration
1. Run the latest Aero Software

   Ensure the Aero Compute Board software is up to date by following these instructions:
   https://github.com/intel-aero/meta-intel-aero/wiki/Upgrade-To-Latest-Software-Release

2. Configure the onboard Altera Max 10 FPGA

   The onboard Altera Max 10 FPGA must be configured to disconnect from the HSUART. Specifically, pins B11 and B12 must be tri-stated.

   A FPGA configuration file (JAM) with the necessary changes is distributed as part of the software release and be program via command: <br> `jam -aprogram /etc/fpga/aero_compute_board.jam`

3. Depending on your use case, you can either **disable the mavlink-router** daemon and consume HSUART (/dev/ttyS1) locally on the compute board OR **configure mavlink-router** to route incoming messages from the flight controller to Aero’s access point, allowing you to communicate to the flight controller over Wifi. 

   **Disabling mavlink router**

    From Aero’s linux shell, disable the mavlink-router daemon to free up the HSUART port. You can disable it with the following command. <br>`/etc/init.d/mavlink-routerd.sh stop`

   **Configuring mavlink router**

   By default, mavlink router is already setup to route packets between the flight controller and different IP endpoints. The only modification that’s needed is to set the correct baud rate to be used on the HSUART. Normally, this is 57600 but can be different depending on how you configure Pixhawk.

   Edit the file `/etc/mavlink-router/main.conf` and update the following with the correct baud.

   _[UartEndpoint uart]_<br>
   _Device = /dev/ttyS1_<br>
   _Baud = 57600_

### Hardware Configuration


