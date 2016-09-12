# Debug


# Recovery
### Below symptoms indicate that the platform is bricked (in other words ‘does not boot’):
* If no console logs are observed **and**
* If splash screen for 'Intel Aero Platform for UAVs' is not observed **and**
* If no LED’s are ON **or** the board is stuck with blue LED always ON

### How to proceed under above conditions:
* Reboot several times to confirm above symptoms persists
* Confirm the Power good LED (D48) does not turn ON at all
* [Get help](https://communities.intel.com/community/tech/intel-aero )

### How to proceed if OS is corrupted (in other words 'kernel does not fully boot'):
If the platform displays splash screen, however stuck or hung during the OS boot, please download a stable copy from here (working on getting a link) and [prepare a USB installer](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart#prepare-usb-installer) to [flash the OS again](https://github.com/intel-aero/meta-intel-aero/wiki/Quickstart#flash-intel-aero-image). 


### Pitfalls:

* **DO NOT** remove power adapter from the Intel Aero board during capsule update. If for some reason BIOS is corrupted on Intel Aero board, please contact Intel via [this forum](https://communities.intel.com/community/tech/intel-aero ).

