# [Is Intel Aero right for me?](#is-intel-aero-right-for-me)

Intel Aero is a set of components to help drone developers design and build their own drones:
* __Drone hardware integrators__ can use the individual components : Intel Aero Compute Board, Intel Aero Vision Accessory Kit, Intel Aero Enclosure Kit
* __Software developers__ can use the Intel Aero Ready To Fly ("RTF") kit to start coding and run flight tests without assembling a drone themselves. Important: this kit is not a consumer product but a software development kit for professionals. If you are looking for a consumer product, we highly recommend Yuneec's [Typhoon H](https://www.yuneec.com/en_US/products/typhoon/h/overview.html).

Typically, a professional drone project targeting production and certification would require a collaboration between hardware and software specialists. Both could start working in parallel and end up with a product using Intel Aero Compute Board, probably Intel RealSense 3D sensors, your choice of motors, propellers frame and a software you would develop for your specific needs.

As a professional, you'll have to follow the laws and regulations of your country. As an example, consult the [Federal Aviation Authority](https://www.faa.gov/uas/) website on Unmanned Aircraft Systems.

# [Intel Aero: ressources, support, links](#intel-aero-ressources-support-links)

Intel Aero Ready to Fly Drone:
* [Intel Aero Ready to Fly Drone: Product page](https://software.intel.com/en-us/aero/drone-dev-kit)
* [Intel Aero Ready to Fly Drone: Overview](http://www.intel.com/content/www/us/en/support/boards-and-kits/intel-aero-kits/000023271.html)
* [Intel Aero Ready to Fly Drone: Specifications](http://www.intel.com/content/www/us/en/support/boards-and-kits/intel-aero-kits/000023271.html)
* [Intel Aero Ready to Fly Drone: Package contents](http://www.intel.com/content/www/us/en/support/boards-and-kits/intel-aero-kits/000023269.html)
* [Intel Aero Ready to Fly Drone: Getting started PDF](http://www.intel.com/content/dam/support/us/en/documents/boardsandkits/aero/intel-aero-rtf-drone-getting-started.pdf)
* [Intel Aero Ready to Fly Drone: Presentation Video](https://www.youtube.com/watch?v=22tXN2RRK7M)

Intel Aero Compute Board:
* [Intel Aero Compute Board: Product page](https://software.intel.com/en-us/aero/dev-kit)

Intel Aero Vision Kit:
* [Intel Aero Vision Kit: Product page](https://software.intel.com/en-us/aero/vision-kit)
* [Intel Aero Vision Kit: Presentation Video](https://www.youtube.com/watch?v=B_ahdR4od2Q)

Intel Aero Enclosure kit:
* [Intel Aero Enclosure kit](https://software.intel.com/en-us/aero/enclosure)

Support:
* [This documentation wiki on github](https://github.com/intel-aero/meta-intel-aero/wiki)
* [Intel Aero official support forum](https://communities.intel.com/community/tech/intel-aero)
* [Intel RealSense official support forum](https://communities.intel.com/community/tech/realsense)
* [Return Requests for Intel Aero Products](http://www.intel.com/content/www/us/en/support/boards-and-kits/intel-aero-kits/000023364.html)

Software:
* [Intel Aero Sources: github.com/intel-aero](https://github.com/intel-aero/meta-intel-aero)
* [Intel Aero Software: Release notes](https://github.com/intel-aero/meta-intel-aero/wiki/Software-Release-Notes
)
* [PX4 Sources: github.com/PX4](https://github.com/PX4/Firmware)
* [UEFI BIOS: Enabled by InsydeH2O](https://www.insyde.com/insydeh2o-intel-aero)

Assembling:
* [Connecting Intel Aero Compute Board and Intel RealSense R200](http://www.intel.com/content/www/us/en/support/boards-and-kits/000023235.html)
* [Assembling Intel Aero Compute Board, Vision Kit and Enclosure](http://www.intel.com/content/dam/support/us/en/documents/boardsandkits/aero/aero-platform-uavs-mechanical-assembly-guide.pdf)
* [Connecting a Pixhawk Flight Controller to the Intel Aero Compute Board](http://www.intel.com/content/dam/support/us/en/documents/boardsandkits/aero/apu-161110-pixhawk-flight-guide.pdf)


# [OSes and SW development methods](#oses-and-sw-development-methods)

## OSes
By default, Intel Aero board and Intel Aero Ready To Fly kit are delivered with a Yocto build already flashed. [Yocto project](https://www.yoctoproject.org/) is an open source set of tools for embedded professionals. It's great to know Yocto is fully supported by Intel on Intel Aero, as it is a well know in the aerospace industry. It means you have a clear path to production with Yocto. You can also benefit from [WindRiver](https://www.windriver.com/announces/yocto-project/wind-river_yocto-fact-sheet.pdf)'s commercial support and enhancements in terms of security, performance and manageability. The UEFI BIOS is maintained by (InsydeH20)[https://www.insyde.com/insydeh2o-intel-aero].

That said, many developers may prefer prototyping with typical linux distributions like [Ubuntu](https://www.ubuntu.com/). Intel is not supporting nor shipping Ubuntu on Intel Aero, but the community may publish recipes on how to install Ubuntu manually. Ubuntu on Intel Aero will NOT allow you to access the cameras from the Computer Vision kit (due to kernel patches not being ported), but you can buy a USB-OTG connected (Intel RealSense ZR300](https://click.intel.com/intelr-realsensetm-development-kit-featuring-the-zr300.html) or the older [R200](https://click.intel.com/intelr-realsensetm-developer-kit-r200-2141.html) and plug it with the Intel Aero Compute Board or Intel Aero Ready to Fly Drone with a USB-OTG cable during development.

## Development languages
You are then free to code in the language of your choice. Typical choices by drone software developers include:
* Python high level programming and prototyping, with a proposed selection of libraries for flight control and computer vision
* C/C++ programming
* ROS, the [Robotic Operating System](http://www.ros.org/). A basic installation is provided by Intel on our Yocto binary build.

## Development environments
In terms of development environment, you can:
* Code on Intel Aero itself, with a keyboard and HDMI screen connected. The hardware capabilities are sufficient to support a desktop environment but you may want to use your development workstation instead.
* Code on your workstation and upload the code to Intel Aero for execution. You can then use the IDE of your choice.
* Code on Intel Aero in command line over ssh, using an editor like nano or vim.
* Code on your workstation only, if you do not have Intel Aero hardware. Simulators like Gazebo and SITL are available to simulate the drone and flight controller.


# [What’s in the box, what’s not in the box](#whats-in-the-box-whats-not-in-the-box)

## Contents of the kits

|                                | Compute Board kit | Ready to Fly kit | Vision Accessory kit | Enclosure kit |
| ------------------------------ |:-----------------:|:----------------:|:--------------------:|:---------------:|
| Compute Board                  |         YES       |         YES      |          no          | no |
| Flight Controller              |         no        |         YES      |          no          | no |
| RealSense 200 3D camera        |         no        |         YES      |          YES         | no |
| Monochome camera               |         no        |         YES      |          YES         | no |
| RGB 8Mp camera                 |         no        |         YES      |          YES         | no |
| frame, ESC, motors, propellers |         no        |         YES      |          no          | no |
| Radio emitter/receiver         |         no        |         YES      |          no          | no |
| Wifi antennas                  |         YES       |         YES      |          no          | no |
| Enclosure                      |         no        |         YES      |          no          | YES |
| Power supply                   |         YES       |         no       |          no          | no |
| Power supply cable adapter     |         YES       |         no       |          no          | no |
| OTG USB 2.0 cable              |         YES       |         no       |          no          | no |
| OTG USB 3.0 cable              |         no        |         no       |          no          | no |
| Micro HDMI cable               |         no        |         no       |          no          | no |
| USB 3.0 hub                    |         no        |         no       |          no          | no |
| LiPo battery                   |         no        |         no       |          no          | no |
| LiPo charger                   |         no        |         no       |          no          | no |

## Photos of the kits
* Intel Aero Compute Board
![unboxing Intel Aero Compute Board](/intel-aero/Documents/raw/master/doc_photos/unboxing_Intel_Aero_Compute_Board_small.jpg)
[link to the hi-resolution photo](/intel-aero/Documents/raw/master/doc_photos/unboxing_Intel_Aero_Compute_Board.jpg)

* Intel Aero Vision Accessory kit
![unboxing Intel Aero Vision Accessory kit](/intel-aero/Documents/raw/master/doc_photos/unboxing_Intel_Aero_Computer_Vision_kit.jpg)
[link to the hi-resolution photo](/intel-aero/Documents/raw/master/doc_photos/unboxing_Intel_Aero_Computer_Vision_kit_small.jpg)

* Intel Aero Ready to Fly kit
![unboxing Intel Aero Vision Accessory kit](/intel-aero/Documents/raw/master/doc_photos/unboxing_Intel_Aero_RTK_kit_small.jpg)
[link to the hi-resolution photo](/intel-aero/Documents/raw/master/doc_photos/unboxing_Intel_Aero_RTK_kit.jpg)

* Intel Aero Enclosure kit
![unboxing Intel Aero Vision Accessory kit](/intel-aero/Documents/raw/master/doc_photos/unboxing_Intel_Aero_Enclosure_kit_small.jpg)
[link to the hi-resolution photo](/intel-aero/Documents/raw/master/doc_photos/unboxing_Intel_Aero_Enclosure_kit.jpg)

## Cables and USB hub

Intel Aero has two ports of interest for software developers: one micro USB 3.0 OTG and one micro HDMI.
Cable adapters are NOT included but you'll need them as soon as you want to update the system or plug a screen on Intel Aero.
You'll need:
* Micro HDMI adapter or cable for the port of your screen: full size HDMI ? DVI ?
* USB OTG adapter: you can reuse an old USB 2.0 OTG adapter or buy a new USB 3.0 OTG adapter.
* If you plan to plug a mouse, keyboard, plus the USB thumb key used to flash the system, you'll need a USB hub. If you plan to plug on top of that some big USB devices like cameras, pick a powered USB 3.0 hub.

## Powering the Intel Aero Ready to Fly kit
If you plan to fly, you'll need a LiPo battery.
As LiPo batteries are difficult to ship and most drone developers already have their batteries and chargers, a battery is not included in the Ready to Fly kit.
LiPo battery specifications:
* capacity 4S, 4000+ mAh
* connector XT60
* size __________

Most LiPo batteries require a LiPo charger-balancer. Some "smart batteries" have a cell balancer included and only require a power adapter.

Note: LiPo batteries are very dense in energy and can be dangerous is not handled properly. If you are not already a RC Hobbyist, working with a professional or joining a RC club may be a good idea.
In case you plan to fly with your drone: airlines have strict rules regarding the transportation of LiPo batteries.

## Wall socket power adapter
The Intel Aero Compute Board already has a wall socket power adapter and cabling, as it is designed to be used as a software development platform standing on your desk.

There is no power adapter provided for the Ready to Fly kit, but you may want to add one if you plan to code for long periods of time and don't want to handle LiPo batteries.
* Power adapter requirements:
  * __________ volts
  * __________ amp
  * _________ plug
* Power adapter cable: The Ready to Fly kit already has a XT60 male connector for the LiPo battery.
But the power supply you'll find will mostly have a 5.5mm male barrel jack plug. That's why you'll need to buy or build a XT60 female to jack 5.5 female cable.

Important: DO NOT PLUG IN wall adapter & battery at the same time.

![Intel Aero Ready to Fly XT60 connector](/intel-aero/Documents/raw/master/doc_photos/cables_XT60_small.jpg)

[link to the hi-resolution photo](/intel-aero/Documents/raw/master/doc_photos/cables_XT60.jpg)

![Power supply jack connector](/intel-aero/Documents/raw/master/doc_photos/cables_jack_small.jpg)

[link to the hi-resolution photo](/intel-aero/Documents/raw/master/doc_photos/cables_jack.jpg)


