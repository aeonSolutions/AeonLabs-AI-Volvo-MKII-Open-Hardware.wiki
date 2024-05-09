[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  Instruments Cluster

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a>  <br>
Last change 26-02-2024
</div>

# Instrument cluster With LCDs
⌛ **Status:** not started >> <sup> PCB Design >>  PCB fabrication <sup>>> Component assembly >> Testing</sup> <br>

For the Instruments cluster with full LCD displays, I'll be using 2x 4" round TFT LCDs sold on AliExpress [here](https://s.click.aliexpress.com/e/_Dc6AUBb) in replacement of the traditional needle gauges for speed and RPM. (...) To run the Instruments Cluster, I'll be using [EspressIF Systems](https://www.espressif.com) [ESP32 S3 microcontroller](https://www.espressif.com/en/products/socs/esp32-s3) a single core Xtensa LX7 Core Processor running at 160MHz with 400Kb RAM. This MCU has wireless radio capabilities that are disabled on the hardware electronics itself for safety concerns. 

<p align="center">
  <img height="250px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/4inch_display.png">
  <a href="http://www.youtube.com/watch?feature=player_embedded&v=CtsGSvPrHLI" target="_blank">
    <img height="250px" src="http://img.youtube.com/vi/CtsGSvPrHLI/mqdefault.jpg" alt="Watch the video"  border="10" />
  </a> <br>
<sup> Click to View on Youtube </sup>
</p>

&nbsp; In regards to safety against theft the electronics will include a cryptographic IC that will be used to match the car owner's VIN number and with all other open hardware electronic components installed on a vehicle. In practical terms, this means, that in the event of theft, to make a specific open hardware work on another vehicle, will require the replacement of the main microcontroller processing unit without the need for specialized tools and equipment.  More information about safety and sensor data validation on this sci. research paper titled "[Validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain‐like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)".

**OEM Connectors** <br>
&nbsp; Since all wiring connectors are proprietary of Volvo, is impossible to buy one connector to solder and do PCB assembly. Nowadays there are a plethora of automotive OEM connectors sold on the internet, what is important is the connector to fit the existing Volvo enclosure housing for a particular electronics. <br>  
I've selected an OEM connector for this open instruments cluster electronics being designed and prototyped. This connector is sold on AliExpress [here](https://s.click.aliexpress.com/e/_DdkxigN).

<p align="center">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/IL-AG5-16S-D3C1.png">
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