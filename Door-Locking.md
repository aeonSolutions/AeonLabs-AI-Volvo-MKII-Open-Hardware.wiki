[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  Door Locking

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a>  <br>
Last change 07-04-2024
</div>

# Door Locking
🟡 **status:** PCB Design  >>  <sup>  PCB fabrication >> Component assembly >> Testing</sup> <br>

&nbsp; To run the door locking electronics and all windows operations (open/close), I'll be using [EspressIF Systems](https://www.espressif.com) [ESP32 C3 microcontroller](https://www.espressif.com/en/products/socs/esp32-c3) a single core Xtensa LX7 Core Processor running at 160MHz with 400Kb RAM. This MCU has wireless radio capabilities that are disabled on the hardware electronics itself for safety concerns. 

<p align="center">
   <img height="300" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_master_door_lock.jpg">
   <img height="300" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo-s60-2001-door_locking_electronics.jpg"> <br>
<sup>Figure 1 - Factory original Door Lock Module </sup>

</p>

**Safety against theft** <br>
&nbsp; In regards to safety against theft the electronics will include a cryptographic IC that will be used to match the car owner's VIN number and with all other open hardware electronic components installed on a vehicle. In practical terms this means, in the event of theft, to make a specific open hardware work on another vehicle, it will require the replacement of the main microcontroller processing unit without the need of specialized tools and equipment. More information about safety and sensor data validation on this sci. research paper titled "[Validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain‐like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)".<br>
&nbsp; Another key open hardware characteristic is how the door-looking system is connected to all other systems in a vehicle. To mitigate theft by key fob cloning the door locking system runs on a separate power line, with its own rechargeable battery, and is independent from all other systems. In everyday usage, nothing changes when a driver wants to open their vehicle, using a simple key fob or a more sophisticated mobile app on their smartphone. What changes is the maximum wireless range a car key can have to turn the engine on, that is reduce to a maximum of 10cm of wireless range, well inside the interior of a vehicle and physical dimensions.    

<br>

**OEM Connectors** <br>
The factory original connector is from [JAE Electronics](https://www.jae.com/en/) reference IL-AG5-30P-D3L2. Sold on [Digikey here](https://www.digikey.be/nl/products/detail/jae-electronics/IL-AG5-30P-D3L2/2139208).

<p align="center">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/wiring_oem_right_angle_connector.jpg">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/wiring_oem_right_angle_connector_2.jpg">
 <br>
<sup>Figure 2 - Connector for the Door module </sup>

</p>

For power delivery and power operations, I've selected the 5557 wire terminal. This connector is sold on AliExpress [here](https://s.click.aliexpress.com/e/_DDwKSJN).

**Component Requirements**:<br>
- IL-AG5-30S-D3C1 sold on [DigiKey here](https://www.digikey.be/en/products/category/rectangular-connectors/2027?s=N4IgTCBcDaIJIBkC0BBA4gViQZgAwGUkARbAYQEYQBdAXyA)

<p align="center">
   <img height="300" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_schematic_right_side_door_module_connector.png"> 

   <img height="300" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_schematic_left_side_door_module_connector.png"> 

</p>

<br>

<p align="center">
   <img height="300px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_left_door_front_wiring_harness.png"> 

   <img height="300px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_right_door_front_wiring_harness.png"> 

</p>

**Open Hardware Electronics** <br>
The KiCad footprint for this open hardware electronics can be found [here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20Footprint). This footprint was carefully measured and It has the exact measurements and dimensions as the ones found on models from 2000 and 2004. If you like it and use it on your own hardware designs please support this project, [click here](https://github.com/sponsors/aeonSolutions) to learn how. Thank you 🙏. 

<p align="center">
   <img height="300" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo-s60-2001-door_locking_electronics_pcb.png"> <br>
<sup>Figure 3 - Current state of PCB design for the door locking module </sup>
</p>

Did you like any of my PCB KiCad Designs? Help and Support my open work by becoming a GitHub sponsor. Starts with only $1 / 1€.

<p align="center">
    <a href="">
        <img height="40" src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/want_to_become_a_sponsor.png">
    </a>
    <a href="https://github.com/sponsors/aeonSolutions">
        <img height="40" src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/become_a_github_sponsor.png">
    </a>
</p>

<br>

#### ![](https://github.com/aeonSolutions/AeonLabs-WIFI-BLE-RFID-NFC-Desk-Contacless-Reader-Writer/blob/main/designs/working_yellow.png) Status: The Door lock module is now being designed.

#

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