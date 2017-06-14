## Flight Controller Block Diagram
![Aero Flight Controller](https://github.com/intel-aero/Documents/blob/master/doc_photos/fcm.png)

* The purpose of the illustration is to focus on the Aero Flight Controller connections.

* The "connectors" and components in this diagram are representational and do not necessarily reflect the actual location on the circuit board assembly. 

* Sizes are not to scale. The Aero Compute Board is larger than the Aero Flight Controller module. 

* All signals from the Aero Flight Controller (except the SDIO interface) are routed through the MAX10 FPGA to the IO Expansion connector.  The pin assignments can be found in the [Hardware Features and Usage]  (https://communities.intel.com/servlet/JiveServlet/download/453901-164636/Intel_Aero_Compute_Board_Hardware_Feature_Usage_v1.pdf) document

* The pin functions from the Aero Flight Controller may vary according to the STM32's pinmux configuration. This diagram reflects the original assignment when the Aero Ready to Fly Drone first shipped and may change in the future.

* The Flight Controller hardware contains a CAN bus transceiver that is not shown in the block diagram because it cannot be used at the same time as USART1 (Motors) which is required by the Intel Aero Ready to Fly Drone.

## Aero Flight Controller Components Usage
     < details >

