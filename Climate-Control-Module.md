[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  Climate Control Module

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a>  <br>
Last change 06-02-2024
</div>

# Climate Control Module
 <img height="20px" src="https://github.com/aeonSolutions/AeonLabs-WIFI-BLE-RFID-NFC-Desk-Contacless-Reader-Writer/blob/main/designs/working_yellow.png"> **Status**:  PCB Design  >> <sup> PCB fabrication >> Component assembly >> Testing</sup> <br>
&nbsp; To run the Climate Control Module electronics, I'll be using [EspressIF Systems](https://www.espressif.com) [ESP32 C3 microcontroller](https://www.espressif.com/en/products/socs/esp32-c3) a single core Xtensa LX7 Core Processor running at 160MHz with 400Kb RAM. This MCU has wireless radio capabilities that are disabled on the hardware electronics itself for safety concerns. 

<p align="center">
  <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_climate_control_module.jpg">
</p>

&nbsp; In regards to safety against theft the electronics will include a cryptographic IC that will be used to match the car owner VIN number and with all other open hardware electronic components installed on a vehicle. In practical terms this means, in the event of theft, to make a specific open hardware work on another vehicle, it will require replacement of the main microcontroller processing unit without the need of specialized tools and equipment.  More information about safety and sensor data validation on this sci. research paper titled "[Validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain‐like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)".

**OEM Connectors** <br>
&nbsp; Since all wiring connectors are proprietary of Volvo, is impossible to buy one one connector to solder and do pcb assembly. Nowadays there are a plethora of automotive OEM connectors sold on the internet, what is important is the connector to fit the existing Volvo enclosure housing for a particular electronics. <br>  


<p align="center">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/wiring_oem_right_angle_connector.jpg">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/wiring_oem_right_angle_connector_2.jpg">
</p>

I've selected an OEM connector for this open climate control electronics being designed and prototyped. This connector is sold on AliExpress [here]().

<br>

**Open Hardware Electronics** <br>
The KiCad footprint for this open hardware electronics can be found [here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20Footprint).  This footprint was carefully measured and It has the exact measurements and dimensions as the ones found on models from 2000 and 2004. If you like it and use it on your own hardware designs please support this project, [click here](https://github.com/sponsors/aeonSolutions) to learn how. Thank you 🙏. 

<p align="center">
  <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_climate_control_unit_pcb.png">
</p>


**PCB components**
- [ALPS rotary encoder c11e15244g1](https://s.click.aliexpress.com/e/_DlEaDVL)

### Compatibility

<p align="center">
 <a href"https://www.apple.com/ios/carplay/">
<img src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/AppleCarPlay-Logo.jpg" height="50">
 </a>
<a href="https://www.android.com/intl/en_be/auto/"> 
 <img src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/android_auto_logo.jpg" height="50">
 </a>
</p>