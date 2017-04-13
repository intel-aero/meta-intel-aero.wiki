## Yocto Project SDKs Explained
Yocto Project SDKs allows you to develop for a target whose OS image was also built by the Yocto Project. Two types of SDK are available: **standard** and **extensible**. 

**The Standard SDK** provides a cross-development toolchain and libraries tailored to the contents of a specific image. You would use the Standard SDK if you want a traditional cross development toolchain experience.

**The Extensible SDK** (eSDK) has tools that allow you to easily add new applications and libraries to an image, modify the source of an existing component and test changes on the target hardware. The main benefit over the standard SDK is improved team workflow due to web based updates and tighter integration with the OpenEmbedded build system.

We recommend that you use the Extensible SDK. This [wiki page](https://wiki.yoctoproject.org/wiki/Extensible_SDK) has links to documentation on building and using eSDKs.

## Building SDK Installers
SDKs are built using the same bitbake environment that is used to build the OS image. The result is a shell script installer.

For the standard SDK `bitbake intel-aero-image -c populate_sdk` 

or for eSDK `bitbake intel-aero-image -c populate_sdk_ext`

Some images contain tools so that developers can develop "on target". Make sure you use a an image that does not contain such packages or the SDK installer will be unnecessarily large. The SDKs job is to provide a toolchain for cross-development so it will never use one that is part of the image.
### Extensible SDK Configuration
When building an eSDK, you have two main options **full** and **minimal**. Minimal installers are about 35MB and require network connectivity to download components on demand. Full installers are much larger (usually over 1GB and even larger, depending on complexity of the image) but fully self contained. Typically you go for a minimal installer if you are in a position to deliver web based updates. Full details on configuration can be found in this [Yocto Project wiki article](https://wiki.yoctoproject.org/wiki/Developer_Workflow_Improvements#Build_and_Publish_eSDK).