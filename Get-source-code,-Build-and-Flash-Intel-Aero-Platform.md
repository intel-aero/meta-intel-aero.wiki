## One Time Pre-requisites 
* Ubuntu 14.04.4 LTS (Recommended) development machine
* Tools required to compile: git, C++ Compiler (g++), makeinfo (or texinfo), gawk, chrpath

## Intel Aero Development Environment Setup:
Follow Introduction to Yocto Development [Environment](http://www.yoctoproject.org/docs/1.8/yocto-project-qs/yocto-project-qs.html) to setup development machine

## Yocto for Intel Aero

### Get sources

To get Yocto **krogoth** branch run the following commands

    git clone -b krogoth http://git.yoctoproject.org/git/poky
    cd poky; export POKYSRC=`pwd`

Add open embedded support by getting _meta-openembedded_ layer

    git clone git://git.openembedded.org/meta-openembedded

Add meta-intel support by getting _meta-intel_ layer

    git clone git://git.yoctoproject.org/meta-intel

Add Intel Aero support by getting _meta-intel-aero_ layer

    git clone https://github.com/intel-aero/meta-intel-aero

Add Intel Aero support by getting _meta-intel-aero_ layer

    git clone https://github.com/intel-aero/meta-intel-aero-connectivity

Add librealsense support by getting _meta-intel-aero-librealsense_ layer

    git clone https://github.com/intel-aero/meta-intel-aero-librealsense.git

### Set environment

Initialize build environment variables by running

    source oe-init-build-env

Add **meta-intel-aero** layers by adding absolute path to _conf/bblayers.conf_

    /home/user/intel-aero/poky/meta-intel-aero \
    /home/user/intel-aero/poky/meta-intel-aero-connectivity \
    /home/user/intel-aero/poky/meta-intel-aero-librealsense \
    /home/user/intel-aero/poky/meta-intel \
    /home/user/intel-aero/poky/meta-openembedded/meta-python \
    /home/user/intel-aero/poky/meta-openembedded/meta-networking \
    /home/user/intel-aero/poky/meta-openembedded/meta-oe \

Copy meta-intel-bsp _conf/local.conf_

    cp $POKYSRC/meta-intel-aero/conf/local.conf conf/local.conf

### Build

**Sato:** Command to build Yocto minimal + X11 + Sato GUI and applications.

    bitbake intel-aero-image

### Prepare USB installer

##### Via Command Line:
**WARNING:** Please verify which is the path of the block device you want to modify (Replace sdX accordingly). Otherwise you can destroy your build system's hard disk!!

    sudo dd if=tmp/deploy/images/genericx86_64/intel-aero-image-genericx86-64.iso of=/dev/sdX bs=1M