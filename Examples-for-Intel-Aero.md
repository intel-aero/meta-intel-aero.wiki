_This page contains examples related to Intel-Aero_
## Add a layer:
Include recipe to enable librealsense 

* git clone https://github.com/intel-aero/meta-intel-aero-librealsense
* Edit build/conf/bblayer.conf and add BBLAYERS += "${TOPDIR}/../meta-intel-aero-librealsense
* Add CORE_IMAGE_EXTRA_INSTALL += "librealsense-graphical-examples" to meta-intel-aero/recipes-core/images/intel-aero-image.bb
* Run bitbake intel-aero-image

Test librealsense
* At the [console](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart#how-to-get-a-console), go to /usr/share/librealsense/examples/
* Run export DISPLAY=:0
* Run ./cpp-capture