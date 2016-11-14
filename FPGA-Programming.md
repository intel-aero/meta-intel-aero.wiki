# MAX 10 FPGA Programming
_References used in this page are from [Altera.com](https://www.altera.com/)_


Intel Aero Dev Kit has integrated a MAX10 FPGA [10M08SAM153](https://www.altera.com/content/dam/altera-www/global/en_US/pdfs/literature/packaging/04r00471-00.pdf) and to use it, following are required:

* JAM STAPL player, which is provided as part of the OS Image
    
   ```
root@intel-aero:/# jam
Jam STAPL Player Version 2.5 (20040526)
Copyright (C) 1997-2004 Altera Corporation
Usage:  jam [options] <filename>
Available options:
    -h          : show help message
    -v          : show verbose messages
    -a<action>  : specify action name (Jam STAPL)
    -d<var=val> : initialize variable to specified value (Jam 1.1)
    -d<proc=1>  : enable optional procedure (Jam STAPL)
    -d<proc=0>  : disable recommended procedure (Jam STAPL)
    -s<port>    : serial port name (for BitBlaster)
    -r          : don't reset JTAG TAP after use
    ```

* Firmware converted to the JAM file format, a sample firmware is located in /etc folder.

    ```
root@intel-aero:/# ls /etc/*.jam
/etc/aerofc_compute_board_only_fpga.jam
    ```
For FPGA Fundamentals you can refer to Altera's [online training](https://www.altera.com/support/training/curricula.html) or check out the Documentation section at the end.

##FPGA Signal mapping:
_Coming soon..._

## Generating a JAM file:
A [JAM file](http://quartushelp.altera.com/16.0/#reference/glossary/def_jam.htm) is a STAPL file in ASCII format, it is interpreted by the jam player to program an FPGA device.

After sucessfully creating and compiling a design with Quartus Prime, the resulting programmable object file (.pof) can be converted by following the instructions [Create JAM, JBC, SVF, or ISC File Dialog Box](http://quartushelp.altera.com/16.0/#program/pgm/pgm_com_create_jam.htm) from the Quartus Help.

This will produce the desired jam file formate to be copied to the Aero platform.

## Copying the JAM file into the device
In this example the process to copy the jam file from a Host PC to the Aero board from a flash drive is described.

It is assumed that the flash drive has a known partition file system (i.e. vfat) and that the JAM file has been copied into the root folder of the flash drive.

On Aero Board:

```
Poky (Yocto Project Reference Distro) 2.1.1 intel-aero /dev/ttyS1
intel-aero login: root
root@intel-aero:~# mkdir temp
root@intel-aero:~# mount -t vfat /dev/sda1 ~/temp
root@intel-aero:~# cp ~/temp/my_fpga_firmware.jam /home/root/
```

## Flashing the MAX10
A sample JAM file is provided in /etc/aerofc_compute_board_only_fpga.jam. The preferred flashing method for the MAX10 device on Intel Aero Board is through the OS command line using a port of the [JAM Standard Test and Programming Language (STAPL) player](http://www.altera.com/support/support-resources/download/legacy/jam/dnl-player.html) (jam).

JAM firmware file will provide the supported actions that can be specified by '-a'. A quick command to check available actions is:

```
root@intel-aero:~# grep ACTION /etc/aerofc_compute_board_only_fpga.jam
ACTION __PROGRAM__ = L0, DO_BLANK_CHECK OPTIONAL, DO_VERIFY RECOMMENDED,
ACTION __BLANKCHECK__ = L17,
ACTION __VERIFY__ = L18,
ACTION __ERASE__ = L24, DO_BLANK_CHECK OPTIONAL,
ACTION __READ_USERCODE__ = L25, L27;
ACTION __CHECK_IDCODE__ = L966, L27;
```

The expected output from the actions specified through '-a' is as follows (the intended behavior for each action depends on how the user codes the design and generates the jam file):

* **PROGRAM**: This will program and verify for correctness the JAM file specified.

    ```
root@intel-aero:/etc# jam -aprogram aerofc_compute_board_only_fpga.jam
Jam STAPL Player Version 2.5 (20040526)
Copyright (C) 1997-2004 Altera Corporation

Device #1 IDCODE is 031820DD
full-chip erasing Max 10 FPGA device(s) ...
programming Max 10 FPGA CFM0 block at sector 4 ...
programming Max 10 FPGA CFM0 block at sector 5 ...
programming Max 10 FPGA UFM block at sector 1 ...
programming Max 10 FPGA UFM block at sector 2 ...
programming Max 10 FPGA UFM block at sector 3 ...
verifying Max 10 FPGA CFM0 block at sector 4 ...
verifying Max 10 FPGA CFM0 block at sector 5 ...
verifying Max 10 FPGA UFM block at sector 1 ...
verifying Max 10 FPGA UFM block at sector 2 ...
verifying Max 10 FPGA UFM block at sector 3 ...
programming Max 10 FPGA DSM block ...
DONE
Exit code = 0... Success
    ```

* **BLANKCHECK**: Once successfully programmed or erased, this action will return whether the device is blank or not.

    Programmed Device:

    ```
root@intel-aero:/etc# jam -ablankcheck aerofc_compute_board_only_fpga.jam
Jam STAPL Player Version 2.5 (20040526)
Copyright (C) 1997-2004 Altera Corporation

Device #1 IDCODE is 031820DD
blank checking Max 10 FPGA CFM0 block at sector 4 ...
Device is not blank
Exit code = 9... Device is not blank
    ```

    Blank Device:

    ```
root@intel-aero:/etc# jam -ablankcheck aerofc_compute_board_only_fpga.jam
Jam STAPL Player Version 2.5 (20040526)
Copyright (C) 1997-2004 Altera Corporation

Device #1 IDCODE is 031820DD
blank checking Max 10 FPGA CFM0 block at sector 4 ...
blank checking Max 10 FPGA CFM0 block at sector 5 ...
blank checking Max 10 FPGA UFM block at sector 1 ...
blank checking Max 10 FPGA UFM block at sector 2 ...
blank checking Max 10 FPGA UFM block at sector 3 ...
DONE
Exit code = 0... Success
    ```

* **VERIFY**: This will ensure that the contents as interpreted by the JAM player where successfully flashed into the FPGA.

    ```
root@intel-aero:/etc# jam -averify aerofc_compute_board_only_fpga.jam
Jam STAPL Player Version 2.5 (20040526)
Copyright (C) 1997-2004 Altera Corporation

Device #1 IDCODE is 031820DD
verifying Max 10 FPGA CFM0 block at sector 4 ...
verifying Max 10 FPGA CFM0 block at sector 5 ...
verifying Max 10 FPGA UFM block at sector 1 ...
verifying Max 10 FPGA UFM block at sector 2 ...
verifying Max 10 FPGA UFM block at sector 3 ...
DONE
Exit code = 0... Success
    ```

* **ERASE**:

    ```
root@intel-aero:/etc# jam -aerase aerofc_compute_board_only_fpga.jam
Jam STAPL Player Version 2.5 (20040526)
Copyright (C) 1997-2004 Altera Corporation

Device #1 IDCODE is 031820DD
full-chip erasing Max 10 FPGA device(s) ...
DONE
Exit code = 0... Success
    ```

* **READ_USERCODE**: When enabled in the jam file , it programs a user defined code that can be used for tracking purposes or version control, if not used the application will return 'FFFFFFFF'.

    ```
root@intel-aero:/etc# jam -aread_usercode aerofc_compute_board_only_fpga.jam
Jam STAPL Player Version 2.5 (20040526)
Copyright (C) 1997-2004 Altera Corporation

Device #1 USERCODE code is FFFFFFFF
DONE
Exit code = 0... Success
    ```

* **CHECK_IDCODE**: returns the 32-bit ID code register from the FPGA.

    ```
root@intel-aero:/etc# jam -acheck_idcode aerofc_compute_board_only_fpga.jam
Jam STAPL Player Version 2.5 (20040526)
Copyright (C) 1997-2004 Altera Corporation

Device #1 IDCODE is 031820DD
Device #1 IDCODE is 031820DD
DONE
Exit code = 0... Success
    ```

## FPGA JTAG Interface:

In Aero Board, the ported JAM STAPL implementation makes use of SOC GPIOs to bit-bang JTAG protocol information and communicate with the MAX10 device.
The GPIOs used are:

Signal | GPIO 
--- | ---
TMS | East 16
TDI | East 22
TCK | East 25
TDO | East 24

Alternatively, the platform exposes a 6-pin connector to be used with a [USB Blaster Cable](https://www.altera.com/content/dam/altera-www/global/en_US/pdfs/literature/ug/ug_usb_blstr.pdf) (if available). The pin out is:

Pin # | Signal
--- | ---
6 | GND
5 | TDO
4 | TCK
3 | TDI
2 | TMS
1 | VCCIO

## Documentation/References:

* [MAX 10 Support](https://www.altera.com/products/fpga/max-series/max-10/support.html): Getting Started, Documentation, How-To Videos, Online Tutorials.
* [MAX 10 FPGA Device Architecture](https://www.altera.com/content/dam/altera-www/global/en_US/pdfs/literature/hb/max-10/m10_handbook.pdf)
* [MAX 10 FPGA Device Overview](https://www.altera.com/content/dam/altera-www/global/en_US/pdfs/literature/hb/max-10/m10_overview.pdf)
* [MAX 10 FPGA Datasheet](https://www.altera.com/content/dam/altera-www/global/en_US/pdfs/literature/hb/max-10/m10_datasheet.pdf)
* [Design Examples](https://cloud.altera.com/devstore/platform/?acds_version=16.0&family=max-10)