[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  ETM

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last change 22-03-2024
</div>

# ETM
**Status:** <br>
I'm planning to design the next open hardware electronics for Volvo P2 / MK2, the ETM throttle body, and make it a direct fit and replacement of the existing factory Volvo hardware and also a direct plug with speeduino ECUs. <br>
Anyone, living in Europe, and available to donate an ETM  throttle body send me a message to [mtpsilva@gmail.com](mailto:mtpsilva@gmail.com). <br>
Thank you 🙏🏻.

#

&nbsp; To run the Engine throttle control unit (ETM), I'll be using [EspressIF Systems](https://www.espressif.com) [ESP32 C3 microcontroller](https://www.espressif.com/en/products/socs/esp32-c3) a single core Xtensa LX7 Core Processor running at 160MHz with 400Kb RAM. This MCU has wireless radio capabilities that are disabled on the hardware electronics itself for safety concerns. <br>

&nbsp; In regards to safety against theft the electronics will include a cryptographic IC that will be used to match the car owner's VIN number and with all other open hardware electronic components installed on a vehicle. In practical terms, this means, that in the event of theft, to make a specific open hardware work on another vehicle, will require the replacement of the main microcontroller processing unit without the need for specialized tools and equipment. More information about safety and sensor data validation on this sci. research paper titled "[Validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain‐like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)". <br>

<br />

## Bosch ETM
**Open Hardware Electronics (OHE)** <br>
  - [Bosch ETM](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/ETM) 
  - [ETM Programmer](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/ETM-Programmer)

## Magneti Marelli ETM
<p align="center">
   <img height="300px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo-etm.jpg">
 <br>
<sup> To the left is a Magneti Marelli ETM. To the right a Bosch ETM </sup>
</p>

### Connector pinout
| PIN   | Function   |   Wire colors           |
|-------|------------|-------------------------|
| Row 1 |            |                         |
|  1    |            | blue w/ red stripe      |
|  2    |            | green w/ yellow stripe  |
|  3    |            | white                   |
| Row 2 |            |                         |
|  4    |            | green                   |
|  5    |            | brown                   |
|  6    |            | green w/ black stripe   |


<br>

**Open Hardware Electronics (OHE)** <br>
(soon!)

<br>

###  Read all about my open hardware projects on ...
<p align="center">
   <a href="https://www.instructables.com/member/mtpsilva/instructables/">
      <img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/instructables_logo.png" height="50">
   </a>

   <a href="https://www.hackster.io/mtpsilva/etm-electronic-throttle-module-for-volvo-p2-72dc89">
      <img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/hackster_io.png" height="50">
   </a>
    <a href="https://medium.com/@mtpsilva">
      <img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/medium.jpg" height="50">
   </a>

   <a href="https://hackaday.io/projects/hacker/1255305">
      <img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/hackday_logo.png" height="50">
   </a>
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

<br>
<br>