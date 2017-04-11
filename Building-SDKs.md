## Yocto Project SDKs Explained
Yocto Project SDKs allows you to develop for a target whose OS image was also built by the Yocto Project. Two types of SDK are available: **standard** and **extensible**. 

**The Standard SDK** provides a cross-development toolchain and libraries tailored to the contents of a specific image. You would use the Standard SDK if you want a traditional cross development toolchain experience.

**The Extensible SDK** (eSDK) has tools that allow you to easily add new applications and libraries to an image, modify the source of an existing component and test changes on the target hardware. The main benefit over the standard SDK is improved team workflow due to tighter integration with the OpenEmbedded build system.

We recommend that you use the Extensible SDK. This [wiki page](https://wiki.yoctoproject.org/wiki/Extensible_SDK) has links to documentation on building and using eSDKs.

## Building SDKs
SDKs are built using the same bitbake environment that is used to build the OS image.

For the standard SDK `bitbake intel-aero-image -c populate_sdk` 

And eSDK `bitbake intel-aero-image -c populate_sdk_ext`

