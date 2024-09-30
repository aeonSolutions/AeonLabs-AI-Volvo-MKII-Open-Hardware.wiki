[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>   Electronics Management System >>  Rear Electronic Module (REM)

<div align="justify">

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last update 30-09-2024
</div>


# Rear Electronic Module (REM)
This is the Rear Electronics Module (REM) for models from 1998 to 2004. This module has the relays and fuses for the cargo compartment and also for the rear backlights. 

<p align="center">
   <img height="300px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_p2_REM_factory_all_connected.jpg">
   <img height="300px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_p2_REM_factory_pcb_front.jpg">
   <img height="300px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_p2_REM_factory_pcb_back.jpg">
<br>
<sup> Figure 1 -  Rear Electronic Module (REM) with all wires and relays connected to the left. factory original hardware electronics to the right</sup>
</p>

To view which functions this module operates and which fuses it connects choose an option below:
- [relays Function](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Relay-Boxes-Diagrams)
- [fuses](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Fuse-Boxes)
- [REM Connector Pinout](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Luggage-Compartment-Relay-Box-(2001‐2004))

<br>

## Hardware Electronics
![](https://github.com/aeonSolutions/AeonLabs-WIFI-BLE-RFID-NFC-Desk-Contacless-Reader-Writer/blob/main/designs/working_yellow.png)  **Status:** <sup> PCB Design  >>  PCB fabrication >> Component assembly >> </sup> Testing <br>

**[revision 06-2024](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Revision-history-of-the-OPEN-REM)** <br>
&nbsp; The main REM microcontroller is the [EspressIF Systems](https://www.espressif.com) [ESP32 S3 microcontroller](https://www.espressif.com/en/products/socs/esp32-s3) a dual core Xtensa LX7 Core Processor running at 240MHz with 512Kb RAM and of 8MB PSRAM. This is the main MCU that is responsible for doing real-time engine management of a vehicle. This hardware revision is a totally new PCB design and a direct replacement of the factory REM found on P2 Volvos. The prototype boards are being fabricated for later testing. <br>

<p align="center">
   <img width="48%" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_p2_REM_pcb_layout.jpg">
   <img width="48%" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_p2_rem_pcb_testing.png">
<br>
<sup> Figure 3 - To the left, 3D rendering in KiCad of the current PCB revision; To the right, the current PCB revision being tested </sup>
</p>

<p align="center">
<strong> <a href="https://aeonsolutions.github.io/sponsor/open_automotive/rem/">Interactive view of the PCB Layout</a> </strong> &nbsp;
  <strong> <a href="https://aeonsolutions.github.io/sponsor/open_automotive/rem/circuit_schematic.html">Interactive view of the circuit schematic</a> </strong> <br>
 <sup>Click to view the latest revision</sup>
</p>

<div align="center">
   <img height="350" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/open_rem_pcb_assembly_factory_enclosure.gif"> <br> <sub> 

  Video 1 - [View in High Resolution on Facebook](https://www.facebook.com/mtpsilva/videos/1166285135027905?idorvanity=1377365273664934) 

</sub> </div>

<br>

&nbsp; In regards to safety against theft the electronics will include a cryptographic IC that will be used to match the car owner's VIN number and with all other open hardware electronic components installed on a vehicle. In practical terms, this means, that in the event of theft, to make a specific open hardware work on another vehicle, will require the replacement of the main microcontroller processing unit without the need of specialized tools and equipment.  More information about safety and sensor data validation on this sci. research paper titled "[Validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain‐like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)". 

&nbsp; To run the electronics for CAN communications I'll be using [EspressIF Systems](https://www.espressif.com) [ESP32 C3 microcontroller](https://www.espressif.com/en/products/socs/esp32-c3) a single core Xtensa LX7 Core Processor running at 160MHz with 400Kb RAM and of 4MB PSRAM. This microcontroller is intended for communication with other hardware electronics in a vehicle and relays validated data to the main microcontroller. It has wireless radio capabilities that are disabled on the hardware electronics itself for safety concerns. Instead, the hardware includes a USB-C port for direct connectivity with the ECU. <br>

Another important feature of this hardware electronics is the personal "CAR KEY". This is a customizable and programmable nano sim card that has stored a custom token access key up to 256 bytes. This access key is also present on any other module of the car and is constantly verified and checked for changes. Any unauthorized change disables running of the car.  ([learn more here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Hardware-Electronics-"Car-Key")).

The KiCad footprints for this open hardware electronics can be found [here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20Footprint).  To view the revision history of this OPEN REM [click here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Revision-history-of-the-OPEN-REM).

<p align="center">
   <img height="100px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_p2_2004_rem_cem_connector_pinout.png"> 
</p>

For more information about wiring and connector pinout for this module [click here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/REM-Connector-Pinout).

### Summary of the Hardware Capabilities
- REM management powered by the ESP32 S3 microcontroller with a clock speed of 240MHz
  - 512kb of RAM
  - 8MB of SRAM
  - 16MB of flash storage
- Power management
  - Voltage sense in all relays
  - active power monitoring

- Module Communications
  - CANBUS FD ( ISO 11898-1.) network communications are managed by a dedicated microcontroller, the ESP32 C3 with a clock speed of 160MHz
  - K-Line communications (ISO 9141-2 ; ISO 14230-2) 

- Security & Data Validation 
  - Data Fingerprint ID for communications ([learn more here](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain%E2%80%90like-Fingerprint-ID-to-a-Data-Repository))
  - Hardware electronics protected by a 256-bit security sim card "Car Key" ([learn more here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Hardware-Electronics-"Car-Key")) 

- USB-C connection 
  - for firmware updates/upgrades 
  - installation of Custom firmware possible ( tunning) 
  - for local troubleshooting of errors on the module and on the CANBUS network 

- Status RGB LED
- this REM allows adding more modules, it has a selectable CAN termination
- Electronic components delimited and well-identified for easier identification and repair

<br>

## Plastic Enclosure
&nbsp;&nbsp; Repairability of the factory's original REM module is difficult, simply because removing the PCB from the enclosure requires proper disassembly equipment and tools.

<p align="center">
<img height="300px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_p2_rem_pcb_inside_enclosure.png">
<img height="300px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_p2_REM_enclosure_front.jpg">
<img height="300px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_p2_REM_enclosure_back.jpg">
<br>
<sup> Figure 3 - Factory Original Plastic Enclosure for the Rear Electronic Module (REM)</sup>
</p>

<br>

### Compatibility

<p align="center">
 <a href"https://www.apple.com/ios/carplay/">
<img src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/AppleCarPlay-Logo.jpg" height="50">
 </a>
<a href="https://www.android.com/intl/en_be/auto/"> 
 <img src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/android_auto_logo.jpg" height="50">
 </a>
</p>

</div>

</div>