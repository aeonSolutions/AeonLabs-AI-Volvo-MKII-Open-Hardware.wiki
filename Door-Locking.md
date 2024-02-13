[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  Door Locking

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a>  <br>
Last change 06-02-2024
</div>

# Door Locking
 <img height="20px" src="https://github.com/aeonSolutions/AeonLabs-WIFI-BLE-RFID-NFC-Desk-Contacless-Reader-Writer/blob/main/designs/working_yellow.png"> 
**status:** PCB Design  >> <sup> PCB fabrication >> Component assembly >> Testing</sup> <br>
&nbsp; To run the door locking electronics and all windows operations (open/close), I'll be using [EspressIF Systems](https://www.espressif.com) [ESP32 C3 microcontroller](https://www.espressif.com/en/products/socs/esp32-c3) a single core Xtensa LX7 Core Processor running at 160MHz with 400Kb RAM. This MCU has wireless radio capabilities that are disabled on the hardware electronics itself for safety concerns. 

<p align="center">
   <img height="300" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_master_door_lock.jpg">
   <img height="300" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo-s60-2001-door_locking_electronics.jpg">
</p>

**Safety against theft** <br>
&nbsp; In regards to safety against theft the electronics will include a cryptographic IC that will be used to match the car owner VIN number and with all other open hardware electronic components installed on a vehicle. In practical terms this means, in the event of theft, to make a specific open hardware work on another vehicle, it will require replacement of the main microcontroller processing unit without the need of specialized tools and equipment. More information about safety and sensor data validation on this sci. research paper titled "[Validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain‐like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)".<br>
&nbsp; Another key open hardware characteristic is on how the door looking system is connected to all other systems in a vehicle. To mitigate theft by key fob cloning the door locking system runs on a separate power line, with its own rechargeable battery, and independent from all other systems. In everyday usage, nothing changes when a driver wants to open their vehicle, using a simple key fob or a more sophisticated mobile app on their smartphone. What changes is the maximum wireless range a car key can have to turn the engine on, that is reduce to a maximum of 10cm of wireless range, well inside the interior of a vehicle and physical dimensions.    

<br>

**OEM Connectors** <br>
&nbsp; Since all wiring connectors are proprietary of Volvo, is impossible to buy one one connector to solder and do pcb assembly. Nowadays there are a plethora of automotive OEM connectors sold on the internet, what is important is the connector to fit the existing Volvo enclosure housing for a particular electronics. <br>  
I've selected an OEM connector for this open door locking electronics being designed and prototyped. This connector is sold on AliExpress [here](https://s.click.aliexpress.com/e/_DEu7qnF).

<p align="center">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/wiring_oem_right_angle_connector.jpg">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/wiring_oem_right_angle_connector_2.jpg">
</p>

For power delivery and power operations I've selected the 5557 wire terminal. This connector is sold on AliExpress [here](https://s.click.aliexpress.com/e/_DDwKSJN).

<br>

**Open Hardware Electronics** <br>
The KiCad footprint for this open hardware electronics can be found [here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20Footprint). This footprint was carefully measured and It has the exact measurements and dimensions as the ones found on models from 2000 and 2004. If you like it and use it on your own hardware designs please support this project, [click here](https://github.com/sponsors/aeonSolutions) to learn how. Thank you 🙏. 

<p align="center">
   <img height="300" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo-s60-2001-door_locking_electronics_pcb.png">
</p>
