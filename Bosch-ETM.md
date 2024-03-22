[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  [ETM](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/ETM)  >> Bosch ETM

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last change 8-02-2024
</div>

# Bosch ETM
[Read on Hackter.io](https://www.hackster.io/mtpsilva/etm-electronic-throttle-module-for-volvo-p2-72dc89)  

Anyone, living in Europe, and available to ~~donate an ETM  throttle body~~ send me a message to [mtpsilva@gmail.com](mailto:mtpsilva@gmail.com). <br>
Now I have one for testing thank you 🙏🏻.

#

&nbsp; To run the Engine throttle control unit (ETM), I'll be using [EspressIF Systems](https://www.espressif.com) [ESP32 C3 microcontroller](https://www.espressif.com/en/products/socs/esp32-c3) a single core Xtensa LX7 Core Processor running at 160MHz with 400Kb RAM. This MCU has wireless radio capabilities that are disabled on the hardware electronics itself for safety concerns. <br>

<p align="center">
   <img width="40%" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/image_2024-01-06_172314912.png"> <br>
<sup> Figure 1 -  Bosch ETM </sup>
</p>

&nbsp; In regards to safety against theft the electronics will include a cryptographic IC that will be used to match the car owner's VIN number and with all other open hardware electronic components installed on a vehicle. In practical terms, this means, that in the event of theft, to make a specific open hardware work on another vehicle, it will require the replacement of the main microcontroller processing unit without the need for specialized tools and equipment. More information about safety and sensor data validation on this sci. research paper titled "[Validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain‐like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)". <br>

<br />

<p align="center">
   <img height="200px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/bosch_etm_pcb_removal.jpg">
   <br> <sup>hardware electronics removed from the plastic enclosure</sup>
</p>

- Electronic Throttle control module (ETM)
  - [Magneti Marelli ETM](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Magneti-Marelli-ETM) 
  - [ETM Programmer](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/ETM-Programmer)

### Open Hardware Electronics (OHE)
 <img height="20px" src="https://github.com/aeonSolutions/AeonLabs-WIFI-BLE-RFID-NFC-Desk-Contacless-Reader-Writer/blob/main/designs/working_yellow.png"> **status:**<sup> PCB Design>></sup> PCB fabrication <sup>>> Component assembly >> Testing</sup> <br>
This OHE is a direct fit and direct replacement of the factory hardware electronics found on Bosch ETMs. It has the simplest electronics and it uses 2 hall sensors that output a PWM analog +5V DC signal. This means is compatible with any open-source ECU such as [Speeduino](https://speeduino.com/home/where-to-buy) and many others. Before running requires programming from the PROG connector to match the sensor specifications of the vehicle that is going to be installed. You can find more info about the programming device [here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/ETM-Programmer) (soon!).
  
<p align="center">
   <img height="200px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/ETM_Bosch_pcb.png">
   <br> <sup>open hardware electronics for the Bosch ETM</sup>
</p>


#### Development Status
  
  <p align="center">
<img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/testing_phase_alpha.jpg" height="300">
</p>

#### Pre Sale now available
This PCB is being sold fully assembled and programmed, ready to be installed on the buyer's Volvo factory electronics and ETM. To order and buy send me a message on WhatsApp +32 471 632 520 and include the brand, model, and year of your Volvo. Thank you 🙏.

<br>

### OHE with CAN connectivity
 <img height="20px" src="https://github.com/aeonSolutions/AeonLabs-WIFI-BLE-RFID-NFC-Desk-Contacless-Reader-Writer/blob/main/designs/working_yellow.png"> **status:**<sup> PCB Design>></sup> PCB fabrication <sup>>> Component assembly >> Testing</sup> <br>
This OHE is a direct fit and direct replacement of the factory hardware electronics found on Bosch ETMs. It has more complex electronics with CAN BUS connectivity. It uses 2 hall sensors that output a PWM analog +5V DC signal and it can be programmed using the CANBUS to match the sensor specifications of the vehicle where is going to be installed. This means is compatible with any open-source ECU such as [Speeduino](https://speeduino.com/home/where-to-buy) and many others.

<p align="center">
   <img height="200px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/ETM_Bosch_can_pcb.png">
   <br> <sup>open hardware electronics for the Bosch ETM</sup>
</p>

#### Development Status
  
  <p align="center">
<img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/testing_phase_alpha.jpg" height="300">
</p>

#### Pre Sale now available
This PCB is being sold fully assembled, and ready to be installed on the buyer's Volvo ETM. Mind you this electronics is not compatible with the Volvo factory electronics. It is compatible with open hardware solutions such as speeduino, the open ECU available on this project, and many other open ECUs. To order and buy send me a message on WhatsApp +32 471 632 520 and include the brand, model, and year of your Volvo. Thank you 🙏.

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