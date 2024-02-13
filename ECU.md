[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  ECU

<div align="justify">

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last update 15-02-2024
</div>

# OPEN ECU
**status:**<sup> PCB Design>></sup> PCB fabrication <sup>>> Component assembly >> Testing</sup> <br>
&nbsp; The current work-in-progress for revision 03-2024 is already available in the [KiCad OPEN ECU](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20OPEN%20ECU) folder. This is an early development and therefore is not functional or working. Any comments and suggestions  for improvements on the current release of the kiCad project files are greatly appreciated and welcoming. <br>
If you like this project and want faster development, prototyping and testing consider a donation of an ECU to help and speed up design of new open hardware electronics, prototype and testing. Send me an email to mtpsilva@gmail.com to know more. Include in the subject "open electronics for Volvo p2". 
Thank you 🙏.

#

&nbsp; To design the open hardware electronics ECU I'll be using what is already available on the open communities in particular the Speeduino project (see its GitHub repository [here](https://github.com/noisymime/speeduino/)). Their open hardware ECU solution is a flexible, fully featured Engine Management Systems (EMS aka ECU) based on the low cost and open source Arduino platform. It provides the hardware, firmware and software components that make up an engine management system, all provided under open licenses. With over 1000 installations, Speeduino has matured into a product that meets the needs of the hobbyist and enthusiast community without driving prices to the levels of traditional aftermarket ECUs.

<p align="center">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/ecu.jpg">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_ecu_hardware_electronics.jpg"> <br>
    <sup>Figure 1 - Factory Original ECU from Volvo</sup>
</p>

&nbsp; To run the main electronics and engine management I'll be using [EspressIF Systems](https://www.espressif.com) [ESP32 C3 microcontroller](https://www.espressif.com/en/products/socs/esp32-c3) a single core Xtensa LX7 Core Processor running at 160MHz with 400Kb RAM and of 4MB PSRAM. This microcontroller serves the purpose of CAN communications with other hardware electronics in a vehicle and relays validated data to the main microcontroller. It has wireless radio capabilities that are disabled on the hardware electronics itself for safety concerns. Instead, the hardware include a USB-C port for direct connectivity with the ECU. <br>

**[revision 12-2023](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20OPEN%20ECU)** <br>
&nbsp; The main MCU, the [MK64FX512VMD12](https://www.nxp.com/products/processors-and-microcontrollers/arm-microcontrollers/general-purpose-mcus/k-series-arm-cortex-m4/k6x-ethernet/kinetis-k64-120-mhz-256-kb-sram-microcontrollers-mcus-based-on-arm-cortex-m4-core:K64_120) from NXP, is a Kinetis® K64 MCU,  Based on Arm® Cortex®-M4 Core, running at 120 MHz and it has 256KB of SRAM (also found on the [Teensy 3.5](https://www.pjrc.com/store/teensy35.html)). This is the main MCU that is responsible to do real-time engine management of a vehicle. The first hardware revision will be made to fit engines with up to 8 cylinders with an option to run bi-fuel systems such as LPG, each with its own engine map configuration. <br>

**[revision 03-2024](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20OPEN%20ECU)** <br>
&nbsp; The main EMS microcontroller is the [EspressIF Systems](https://www.espressif.com) [ESP32 S3 microcontroller](https://www.espressif.com/en/products/socs/esp32-s3) a dual core Xtensa LX7 Core Processor running at 240MHz with 512Kb RAM and of 8MB PSRAM. This is the main MCU that is responsible to do real-time engine management of a vehicle. This hardware revision will be made to fit engines with up to 12 cylinders with an option to run bi-fuel systems such as LPG, each with its own engine map configuration. <br>

&nbsp; In regards to safety against theft the electronics will include a cryptographic IC that will be used to match the car owner VIN number and with all other open hardware electronic components installed on a vehicle. In practical terms this means, in the event of theft, to make a specific open hardware work on another vehicle, it will require replacement of the main microcontroller processing unit without the need of specialized tools and equipment.  More information about safety and sensor data validation on this sci. research paper titled "[Validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain‐like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)".

## Selection of Connectors and Enclosure
&nbsp; I've selected an OEM aluminum enclosure for the open ECU being designed and prototyped. This OEM ECU housing is sold on AliExpress [here](https://s.click.aliexpress.com/e/_Dm1NoOL) and it has a plug connector with 90 pins that should be more than enough for this project. There's also an [ECU housing in aluminum with 121 pin](https://s.click.aliexpress.com/e/_DBkcqgV), one that uses a PCB Mount Header [reference 1241434-1](https://www.te.com/usa-en/product-1241434-1.html). <br>

<p align="center">
   <img height="250" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/ecu_oem_enclosure.png"> <br>
<sup>Figure 2 - Aluminium Enclosure for the ECU hardware electronics</sup>
</p>

## Open Hardware Electronics
&nbsp; **The KiCad Project files for the second revision (rev. 03-2024) of this open hardware electronics is now available!** Find it on the folder "[KiCad OPEN ECU](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20OPEN%20ECU)". This is a non-working and not tested hardware electronics and is intended only for those curious to see the design working happening. If you're not into KiCad, the circuit schematics in a PDF format can be found on the folder "[OPEN ECU Circuit Schematic](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/OPEN%20ECU%20Circuit%20Schematic)". The KiCad footprints for this open hardware electronics can be found [here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20Footprint). To view the full hardware specifications of this open hardware go [here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/OPEN-ECU-Hardware-Specifications).

<p align="center">
  <img height="300" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/OEM_ECU_pcb.png"> <br>
<sup>Figure 3 - Current state of pcb design for the OPEN ECU </sup>
</p>

<br>

<p align="center">
This OPEN ECU is being partially sponsored by <br>
    <a href="https://www.te.com/usa-en/product-1241434-1.html">
       <img height="50" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/TE_Connectivity_logo.png">
    </a>
    <a href="https://www.nxp.com/products/processors-and-microcontrollers/arm-microcontrollers/general-purpose-mcus/k-series-arm-cortex-m4/k6x-ethernet/kinetis-k64-120-mhz-256-kb-sram-microcontrollers-mcus-based-on-arm-cortex-m4-core:K64_120">
       <img height="50" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/nxp_corp_logo.png">
    </a>
</p>

Liked any of my PCB KiCad Designs? Help and Support my open work by becoming a GitHub sponsor. Starts with only $1 / 1€.

<p align="center">
    <a href="">
        <img height="40" src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/want_to_become_a_sponsor.png">
    </a>
    <a href="https://github.com/sponsors/aeonSolutions">
        <img height="40" src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/become_a_github_sponsor.png">
    </a>
</p>

<br>



#### ![](https://github.com/aeonSolutions/AeonLabs-WIFI-BLE-RFID-NFC-Desk-Contacless-Reader-Writer/blob/main/designs/working_yellow.png) Status: The OPEN ECU is now for fabrication.
  
  <p align="center">
<img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/testing_phase_alpha.jpg" height="300">
</p>

<br>

### Engine Sensors

**Camshaft Position Sensor (CMP)** <br>
The Camshaft Position Sensor is an inductive 2-wire sensor with a typical permanent magnet resistance of 125.5±17 Ohm used in an internal combustion engine to monitor the position or rotational speed of the crankshaft while this information is used by engine management systems to control the fuel injection or the ignition system timing and other engine parameters. It is powered by 5V DC and it produces a quadratic wave function that varies according to the engine RPM. A failed crankshaft position sensor will often cause your Volvo S60 to crank without starting or may cause it to die intermittently. 

<p align="center">
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/cranck_position_sensor.png">
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/cranck_position_sensor2.png">

</p>

**Mass Air Flow (MAF) Sensor** & **Inlet Air Temperature (IAT) sensor** <br>
If the mass air flow sensor or MAF meter in your Volvo S60 is failing, you’ll notice in addition to the check engine light that your engine may crank and not start, or that the engine speed surges at idle.

<p align="center">
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_maf_sensor.png">
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_maf_sensor_pinout.png">
</p>


- [Arduino-MAF (SAAB)](https://github.com/ihitsov/Arduino-MAF) by [Ivaylo Hitsov](https://github.com/ihitsov)

**Manifold Absolute Pressure (MAP) Sensor** <br>
This is a +5V, 3 wire sensor. 
A failed Manifold Absolute Pressure Sensor will often have no noticeable symptoms beyond a check engine light, but it does cause your Volvo S60 to operate inefficiently and produce higher emissions. 
<p align="center">
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_map_sensor.png">
</p>

**Fuel Level Sensor** <br>
A failed or malfunctioning fuel level sender can cause the gas gauge in your Volvo S60 to be inaccurate or read empty or E despite the fuel level.
<p align="center">
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_fuel_sensor.jpg">
</p>

**Coolant Temperature sensor** <br>
This is a +5V, 2-wire sensor. 
If your engine coolant temperature sensor has failed, you may notice one of several symptoms: your temperature gauge doesn’t move, your engine overheats without warning, your radiator fans don’t switch on, or they don’t switch off. 

<p align="center">
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo-coolant-temperature-sensor.jpg">
</p>

**Throttle Position Sensor (TPS)** <br>

<br>

**Electronic Throttle control module** (ETM)
  - [Bosch ETM](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/ETM) 
  - [Magneti Marelli ETM](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Magneti-Marelli-ETM) 
  - [ETM Programmer](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/ETM-Programmer)

<p align="center">
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo-etm.jpg">
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/image_2024-01-06_172314912.png">
</p>

**Clutch Starter Safety Switch. Position Sensor** <br>
This is a +5V, 2-wire sensor. 
This +5V sensor is used to measure linear or rotary displacement in various applications. For manual transmissions, it is used for the clutch position on the master cylinder or the clutch release bearing. It can also be used at the gearshift lever to detect all gears' positions.  

<p align="center">
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/clutch_sensor.png">
</p>

**Knock Ignition Sensor (KIS)** <br>
The knock sensor is a +5V 2-wire piezoelectric unit, where the concussion of ignition induces a voltage that steadily increases as the crank gets closer to firing at TDC (=bad). The ECU reads this and adjusts the timing. A failed Knock Sensor will often have no noticeable symptoms beyond a check engine light or engine ping or knock, but it does cause your Volvo S60 to operate inefficiently and produce higher emissions. 
<p align="center">
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/knock_ignition_sensor.png">
</p>

**Accelerator Pedal Position Sensor. Accelerator Pedal Control.**  <br> 
<sup> Typical Part number [31358693](https://usparts.volvocars.com/p/Volvo__S60/Accelerator-Pedal-Sensor/49477165/31358693.html) </sup> <br>
 A sensor used to measure pedal position in a electrically driven "Drive By Wire" throttle body vehicle. This is a +5V DC 6-pin resistive sensor.
Pinout (from left to right:

1. Sensor output (sub)
2. GND (sub)
3. +5V DC (sub)
4. Sensor output (main)
5. GND (main)
6. +5V DC (main)

<p align="center">
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_accel_pedal_sensor.png">
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_accel_pedal_sensor_pinout.png">
</p>


**O2 sensor** (lambda sensor) <br>
<sup>mandatory, minimum 1 , recommended 2<sup>

How 5-Wire Sensors Work: https://wbo2.com/lsu/lsuworks.htm <br>
Wideband lambda sensor control shield for Arduino: https://controlduino.com/lambda-shield-01s00v00/

**NOx sensor** <br>
<sup>optional<sup>

The NOx sensor for vehicles is an important exhaust gas measurement tool. It cooperates with the vehicle after-treatment system to ensure that the vehicle exhaust emissions meet the standards. The engines of the National IV and National V stages generally have only one NOx sensor installed downstream of the catalyst; the National VI and Euro VI stages have at least two NOx sensors, one upstream and one downstream of the catalyst... [continue reading ...](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/NOx-sensor).

## Engine Valves 
**Fuel Pump** <br>

**Idle Valve** <br>

**FAN Relay** <br>

**Boost Valve** <br>

**VVT** <br>

<br />

###  Read all about my open hardware projects on ...
<p align="center">
   <a href="https://www.instructables.com/member/mtpsilva/instructables/">
      <img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/instructables_logo.png" height="50">
   </a>

   <a href="https://www.hackster.io/mtpsilva/open-ecu-an-open-electronic-control-module-for-vehicles-b1c646">
      <img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/hackster_io.png" height="50">
   </a>
    <a href="https://medium.com/@mtpsilva">
      <img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/medium.jpg" height="50">
   </a>

   <a href="https://hackaday.io/projects/hacker/1255305">
      <img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/hackday_logo.png" height="50">
   </a>
 </p>

### Compatibility

<p align="center">
 <a href"https://www.apple.com/ios/carplay/">
<img src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/AppleCarPlay-Logo.jpg" height="50">
 </a>
<a href="https://www.android.com/intl/en_be/auto/"> 
 <img src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/android_auto_logo.jpg" height="50">
 </a>
</p>

<br>
<br>

## Other ECU related projects
- [Wideband Lambda Controller with Bosch CJ125 and LSU 4.9](https://github.com/oelprinz-org/BL49SP)
- [Controlduino](https://controlduino.com/lambda-shield-01s00v00/)

## ECUs by other Makers

### blitzBOX
ultra-low-cost and mini-sized ECU for speeduino firmware (Rev0.1.9 45 x 58 mm). It has integrated Wideband Lambda Controller with Bosch CJ125 and LSU 4.9
4-Layer highly integrated design - hand soldering possible but only recommended to people with really experienced soldering skills. Hardware is optimized for assembly by professional assembly manufacturer. Supports 4 cylinder full sequential. The GitHub repository for this open ECU can be found here: https://github.com/oelprinz-org/BlitzboxBL49sp

### Gewitterbox
low-cost and small-sized ECU for speeduino firmware (Rev0.0.3 80 x 94 mm). It has integrated Wideband Lambda Controller with Bosch CJ125 and LSU 4.9 4-Layer highly integrated design - hand soldering possible but only recommended to people with really experienced soldering skills. Hardware is optimized for assembly by professional assembly manufacturer supports 8 cylinder full sequential. The GitHub repository for this open ECU can be found here: https://github.com/oelprinz-org/Gewitterbox

### SCG-ECU 2.0
The SCG-ECU 2.0 is Standalone ECU for Speeduino and RusEFI, tested on a M112 Mercedes V6 engine (watch it [here](https://www.youtube.com/watch?v=3s2p-b_rBg0)). The GitHub repository for this open ECU can be found here: https://github.com/dvjcodec/SCG-ECU-2.0-STM32F407-8x8.


### microRusEFI ECU Project
[rusEFI](https://github.com/rusefi/rusefi) is a small & cheap engine management system board designed for fully sequential 1, 2, 3 and 4 cylinder applications.


<br>

### PROTEUS ECU Project
[Proteus](https://github.com/mck1117/proteus) is a high-featured board compatible with [rusEFI](https://github.com/rusefi/rusefi) firmware.

<br>

### The Speeduino project
&nbsp; The new way of doing engine management, as it is possible to read on the speeduino website, was born out of a desire to create a completely open, super low cost programmable engine management system without any of the proprietary secrets getting in your way. It has been in development since 2013 and updates to both hardware and the firmware capabilities are made regularly. The Speeduino [community](https://speeduino.com/home/) provide support, advice and contributions to help grow the projects success no matter what your goals. <br>

**Documentation** <br>
The Speeduino online manual can be found at: https://wiki.speeduino.com

**Where to Buy** <br>
[Pre-made Speeduino units/boards are available from a number of official resellers](https://speeduino.com/home/where-to-buy)

These resellers all contribute a portion of sales back to the project to allow for continued development to take place and we encourage sales through them whenever possible. 
 
**Support** <br>
In addition the manual referenced above, Speeduino has a large and very vibrant community of people to help out with your setup or any questions you might add. 

* [Discord](https://discord.gg/YWCEexaNDe)
* [Speeduino Forum](https://speeduino.com/forum) 
* [Facebook](https://www.facebook.com/groups/191918764521976/)

</div>