 [Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >> Rear View Mirror

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a>  <br>
Last change 24-01-2024
</div>

# Rear View Mirror
⌛ **status:** not started <sup> >>  PCB Design  >>  PCB fabrication >> Component assembly >> Testing</sup> <br>

&nbsp; To run the rearview mirror electronics I'll be using [EspressIF Systems](https://www.espressif.com) [ESP32 C3 microcontroller](https://www.espressif.com/en/products/socs/esp32-c3) a single core Xtensa LX7 Core Processor running at 160MHz with 400Kb RAM. This MCU has wireless radio capabilities that are disabled on the hardware electronics itself for safety concerns. Instead, the hardware includes an extra chip for wireless connectivity with a key fob or a mobile app on a smartphone. <br>

<p align="center">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_rear_view_mirror.jpg">
</p>

&nbsp; In regards to safety against theft the electronics will include a cryptographic IC that will be used to match the car owner's VIN number and with all other open hardware electronic components installed on a vehicle. In practical terms this means, in the event of theft, to make a specific open hardware work on another vehicle, it will require the replacement of the main microcontroller processing unit without the need of specialized tools and equipment.  More information about safety and sensor data validation on this sci. research paper titled "[Validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain‐like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)".


If you like this project and want faster development, prototyping, and testing consider a donation or sponsoring the project. Alternatively, one can buy and donate a rearview mirror to help and speed up the design of new open hardware electronics, prototype, and testing. Send me an email to [mtpsilva@gmail.com](mailto:mtpsilva@gmail.com) to know more. Include in the subject "open electronics for Volvo p2". Thank you 🙏.

<br>

**OEM Connectors** <br>
&nbsp; Since all wiring connectors are proprietary of Volvo, is impossible to buy one connector to solder and do PCB assembly. Nowadays there are a plethora of automotive OEM connectors sold on the internet, what is important is the connector to fit the existing Volvo enclosure housing for a particular electronics. <br>  
I've selected an OEM connector for this open rear-view mirror electronics being designed and prototyped. This connector is sold on AliExpress [here]().

<p align="center">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/wiring_oem_right_angle_connector.jpg">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/wiring_oem_right_angle_connector_2.jpg">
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