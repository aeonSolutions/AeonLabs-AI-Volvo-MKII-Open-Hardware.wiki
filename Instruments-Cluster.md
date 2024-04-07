[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  Instruments Cluster

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a>  <br>
Last change 07-04-2024
</div>

# Instruments Cluster
 <img height="20px" src="https://github.com/aeonSolutions/AeonLabs-WIFI-BLE-RFID-NFC-Desk-Contacless-Reader-Writer/blob/main/designs/working_yellow.png"> **Status**: PCB Design  >> <sup> PCB fabrication >> Component assembly >> Testing</sup> <br>

&nbsp; To run the Instruments Cluster, I'll be using [EspressIF Systems](https://www.espressif.com) [ESP32 C3 microcontroller](https://www.espressif.com/en/products/socs/esp32-c3) a single core Xtensa LX7 Core Processor running at 160MHz with 400Kb RAM. This MCU has wireless radio capabilities that are disabled on the hardware electronics itself for safety concerns. 

<p align="center">
   <img height="300" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/1970-01-03%2016.50.06.jpg">
</p>

&nbsp; In regards to safety against theft the electronics will include a cryptographic IC that will be used to match the car owner's VIN number and with all other open hardware electronic components installed on a vehicle. In practical terms, this means, that in the event of theft, to make a specific open hardware work on another vehicle, will require the replacement of the main microcontroller processing unit without the need for specialized tools and equipment.  More information about safety and sensor data validation on this sci. research paper titled "[Validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain‐like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)".

**OEM Connectors** <br>
The factory original connector is from [JAE Electronics](https://www.jae.com/en/) reference IL-AG5-14P-D3T2. Sold on [Digikey here](https://www.digikey.be/en/products/detail/jae-electronics/IL-AG5-14P-D3T2-A/18996201?s=N4IgTCBcDaIJIBkC0BBA4gViQRgCwAUkARAZgBUIBdAXyA).

<p align="center">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/IL-AG5-16S-D3C1.png">
</p>

**Component requiements**:<br>
- IL-AG5-14S-D3C1-A sold on [DigiKey here](https://www.digikey.be/en/products/detail/jae-electronics/IL-AG5-14S-D3C1-A/1969236?s=N4IgTCBcDaIJIBkC0BBA4gViQRgCwGUkARAZgGFsQBdAXyA)

<p align="center">
   <img height="300px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_schematic_instruments_cluster_connector.png">
</p>

**Open Hardware Electronics** <br>
The KiCad footprint for this open hardware electronics can be found [here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20Footprint). This footprint was carefully measured and It has the exact measurements and dimensions as the ones found on models from 2000 and 2004. If you like it and use it on your own hardware designs please support this project, [click here](https://github.com/sponsors/aeonSolutions) to learn how. Thank you 🙏. 

<p align="center">
   <img height="300" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_instruments_cluster_pcb.png">
</p>

<br>

# How to Retrofit an R Style Instruments Cluster
To retrofit an R Style Instruments Cluster with the blue dial gauges you will need:
- 4x R-style blue gauge dials 
- 4x M3 Standoff Spacers with 12mm height sold on AliExpress ([see here](https://s.click.aliexpress.com/e/_DBrLK9B)) (models up to 2004)
- The 4x LED retro Illumination add-ons below  (models up to 2004)

### LED retro Illumination 
 <img height="20px" src="https://github.com/aeonSolutions/AeonLabs-WIFI-BLE-RFID-NFC-Desk-Contacless-Reader-Writer/blob/main/designs/working_green.png"> **status:**<sup> PCB Design  >> PCB fabrication >> Component assembly >> Testing</sup> >> ON SALE NOW! <br>
<sup>  (models up to 2004) </sup> <br>


PCBs made to fit each gauge in the instrument cluster for LED retro illumination.

  - [Fuel Gauge LED retro illumination](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Fuel-Gauge-LED-retro-illumination)
  - [Temperature Gauge LED retro illumination](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Temperature-Gauge-LED-retro-illumination)
  - [Engine RPM Gauge LED retro illumination](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Engine-RPM-Gauge-LED-retro-illumination)
  - [Speed Gauge LED retro illumination](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Speed-Gauge-LED-retro-illumination)

<p align="center">
<img width="40%" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_p2_instruments_cluster_led_upgrade2.jpg">
<img width="40%" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_p2_instruments_cluster_led_upgrade6.jpg">
<br>
<sup> Figure 4 -  An Instruments Cluster with RGB LED upgrade </sup>
</p>

To read detailed instructions in tutorial format go to [Hackster.IO]() (soon!). Alternatively on [Swedespeed.com](https://www.swedespeed.com/threads/r-design-retro-fit-gauges.405561/) for models from 2005 and above.  

The gauge dials are being sold as a kit, meaning, the buyer will have to do soldering and component assembly, and there's also the option of fully assembled and ready to be installed on the buyer's dashboard dials. Don't forget to view the LED add-on for the [rear back doors](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/LED-retro-illumination-Mod-(back-doors)).  

To order and buy, go to my [store on Tindie.com](https://www.tindie.com/products/aeonlabs/instruments-cluster-led-upgrade-kit-for-volvo-p2/). <br>
For technical support during installation send me a message on WhatsApp +32 471 632 520.
Thank you 🙏.
<br>

# How to Retrofit the OPEN Instruments Cluster
To replace the factory Volvo Instruments Cluster with the OPEN Instruments Cluster you will need:
- The OPEN Instruments Cluster Hardware electronics (soon!)

To read detailed instructions in tutorial format go to [Hackster.IO]() (soon!). 

### LED retro illumination with LCD TFT Color Display

 - [Engine RPM Gauge](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Engine-RPM-Gauge-LED-retro-illumination-with-LCD-TFT-Display)
 - [Speed RPM Gauge](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Speed-Gauge-LED-retro-illumination-with-LCD-TFT-Display)


### Compatibility

<p align="center">
 <a href"https://www.apple.com/ios/carplay/">
<img src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/AppleCarPlay-Logo.jpg" height="50">
 </a>
<a href="https://www.android.com/intl/en_be/auto/"> 
 <img src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/android_auto_logo.jpg" height="50">
 </a>
</p>

#

#### Other useful projects
**[Arduino OLED Animations](https://github.com/upiir/arduino_oled_animations)** by [Upir](https://github.com/upiir) <br>

**[image2cpp](https://javl.github.io/image2cpp/)** by [Jasper van Loenen](https://github.com/javl)<br>
image2cpp is a simple tool to change images into byte arrays (or arrays back into images) for use with (monochrome) displays such as OLEDs on your Arduino or Raspberry Pi.