_Prior to developing on Intel-Aero, familarize yourself with yocto [project quick start](http://www.yoctoproject.org/docs/2.1/yocto-project-qs/yocto-project-qs.html)_

***

## Develop on Intel Aero
### Example to add a layer:
Include recipe to enable librealsense 

* git clone https://github.com/intel-aero/meta-intel-aero-librealsense
* Edit build/conf/bblayer.conf and add BBLAYERS += "${TOPDIR}/../meta-intel-aero-librealsense
* Add CORE_IMAGE_EXTRA_INSTALL += "librealsense-graphical-examples" to meta-intel-aero/recipes-core/images/intel-aero-image.bb
* Run bitbake intel-aero-image

Test librealsense
* At the [console](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart#how-to-get-a-console), go to /usr/share/librealsense/examples/
* Run export DISPLAY=:0
* Run ./cpp-capture

***

### Example to create a new recipe:
* Follow [YoctoProject Guide](http://www.yoctoproject.org/docs/current/dev-manual/dev-manual.html#new-recipe-writing-a-new-recipe)

***

### Example to create a new recipe from existing source via devtool(Reference Yocto Project):
* [devtool](https://wiki.yoctoproject.org/wiki/Application_Development_with_Extensible_SDK) is a Yocto tool that simplifies application development by generating recipes from source code, deploying resulting package and even allows building of image with that package included
* Follow [YoctoProject Guide for creating a recipe from existing source](https://wiki.yoctoproject.org/wiki/Application_Development_with_Extensible_SDK#Creating_a_recipe_from_existing_source)

***

### Developing an application:
_This section shows how to develop a simple Hello World C application on Intel Aero board (Referred from [Yocto Project](https://www.yoctoproject.org/sites/default/files/ypdd-2016.04-san_diego_1.pdf))._ _Set up your development environment as described in [Intel Aero Development Environment Setup](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart#intel-aero-development-environment-setup) section and then follow below procedure._
* Create a directory for new application in meta-intel-aero layer:

     ``mkdir $POKYSRC/meta-intel-aero/recipes-core/hello``

* Create a directory for files needed for new application:

     ``mkdir $POKYSRC/meta-intel-aero/recipes-core/hello/files``

* Create hello.c file as shown below:
     
     ``vi $POKYSRC/meta-intel-aero/recipes-core/hello/files/hello.c``

  and add below lines to hello.c file:

   ```C
   #include <stdio.h>    
   int main()     
   {     
       printf("Hello World\n");      
       return 0;      
   }
   ```

* Create a recipe file for new application ‘_hello_1.0.bb_’ as shown below:

     ``vi $POKYSRC/meta-intel-aero/recipes-core/hello/hello_1.0.bb``

   and add below lines to hello_1.0.bb file:

   ```
   DESCRIPTION = "Hello World example"
   LICENSE = "MIT"
   LIC_FILES_CHKSUM = "file://${COREBASE}/meta/COPYING.MIT;md5=3da9cfbcb788c80a0384361b4de20420"
   S = "${WORKDIR}"
   SRC_URI = "file://hello.c"

   do_compile() {
    ${CC} hello.c -o hello
   }

   do_install() {
   install -d -m 0755 ${D}/${bindir}
   install -m 0755 hello ${D}/${bindir}/hello
   }
```

* Add new application to Intel Aero image by adding below line to _$POKYSRC/meta-intel-aero/recipes-core/images/intel-aero-image.bb_

     ``IMAGE_INSTALL += "hello"``

* There are two ways to build and run your new application:

  1. **Build your application as a package:**
    + Run below command to build your application as a package:

      ``bitbake hello``

    + Your package will be created in "_tmp/deploy/rpm/core2_64/_" directory.
    + Transfer "_hello-1.0-r0.core2_64.rpm_" from above directory to Intel Aero board via USB flash drive, micro SD card, or scp command.
    + To install your new application on the Intel Aero run below command on [Intel Aero console](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart#how-to-get-to-a-console):

      ``smart install hello-1.0-r0.core2_64.rpm``

   2. **Rebuild entire Intel Aero image with your application:**

     + Run below command to include new application in Intel Aero image:

         ``bitbake intel-aero-image``

     + [Prepare USB installer](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart#prepare-usb-installer) and [Flash Intel Aero image](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart#flash-intel-aero-image).
* At the [console prompt](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart#how-to-get-to-intel-aero-console), type “hello” to execute your new application:

  `` hello ``

* You will see "Hello World" output on the console as shown below:

  `` Hello World ``