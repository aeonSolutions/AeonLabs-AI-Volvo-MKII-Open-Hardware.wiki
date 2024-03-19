[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  Electronic Stability Control

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last change 24-01-2024
</div>

# Electronic Stability Control (ESC)
⌛ **status:** not started <sup> >>  PCB Design  >>  PCB fabrication >> Component assembly >> Testing</sup> <br>

Electronic Stability Control (ESC) helps the driver avoid skidding and improves the car's traction. The driver display shows this symbol when the system is engaged. Braking from the system may be heard as a pulsing sound, and the car may accelerate more slowly than expected when applying the throttle.

<p align="center">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_steering_angle.jpg">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_yaw_sensor.jpg">
</p>

&nbsp; To run the main electronics for Electronic Stability Control I'll be using [EspressIF Systems](https://www.espressif.com) [ESP32 S3 microcontroller](https://www.espressif.com/en/products/socs/esp32-s3) a dual-core Xtensa LX7 Core Processors running at 240MHz with 512Kb RAM and of 16MB PSRAM. This MCU has wireless radio capabilities that are disabled on the hardware electronics itself for safety concerns. <br>
&nbsp; In regards to safety against theft the electronics will include a cryptographic IC that will be used to match the car owner's VIN number and with all other open hardware electronic components installed on a vehicle. In practical terms this means, in the event of theft, to make a specific open hardware work on another vehicle, it will require the replacement of the main microcontroller processing unit without the need of specialized tools and equipment.  More information about safety and sensor data validation on this sci. research paper titled "[Validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain‐like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)".


If you like this project and want faster development, prototyping, and testing consider a donation or sponsoring the project. Alternatively, one can buy and donate any Electronics from the ESC to help and speed up the design of new open hardware electronics, prototype, and testing. Send me an email to [mtpsilva@gmail.com](mailto:mtpsilva@gmail.com) to know more. Include in the subject "open electronics for Volvo p2". Thank you 🙏.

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