[![Telegram](https://img.shields.io/badge/join-telegram-blue.svg?style=for-the-badge)](https://t.me/+W4rVVa0_VLEzYmI0)
 [![WhatsApp](https://img.shields.io/badge/join-whatsapp-green.svg?style=for-the-badge)](https://chat.whatsapp.com/FkNC7u83kuy2QRA5sqjBVg) 
 [![Donate](https://img.shields.io/badge/donate-$-brown.svg?style=for-the-badge)](http://paypal.me/mtpsilva)
 [![Say Thanks](https://img.shields.io/badge/Say%20Thanks-!-yellow.svg?style=for-the-badge)](https://saythanks.io/to/mtpsilva)
![](https://img.shields.io/github/last-commit/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware?style=for-the-badge)
<a href="https://trackgit.com">
<img src="https://us-central1-trackgit-analytics.cloudfunctions.net/token/ping/lpkxg8capf0t6hv9cqrl" alt="trackgit-views" />
</a>
![](https://views.whatilearened.today/views/github/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware.svg)
[![Open Source Love svg1](https://badges.frapsoft.com/os/v1/open-source.svg?v=103)](#)
[![GitHub Forks](https://img.shields.io/github/forks/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware.svg?style=social&label=Fork&maxAge=2592000)](https://www.github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/fork)
[![contributions welcome](https://img.shields.io/badge/contributions-welcome-brightgreen.svg?style=flat&label=Contributions&colorA=red&colorB=black	)](#)
[<img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" data-canonical-src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="30" />](https://www.buymeacoffee.com/migueltomas)
<a href="https://github.com/sponsors/aeonSolutions">
   <img height="40" src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/become_a_github_sponsor.png">
</a>

<p align="center">
   <img src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_mk2_banner.png" height="100%">
</p>

[PCB-Prototyping-Catalogue](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue)  >>  [Vehicle Automation](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/tree/main/Vehicle%20Automation)  >> [Volvo P2 Open Hardware](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)



<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a><br>
Last update 11-02-2024
</div>

<div align="justify">

# 🟢 Open Hardware Electronics for Volvo P2 platform

**The problem** <br>
&nbsp; Nowadays, repairing hardware electronics is impossible or almost impossible. Current practice forces a car owner to replace instead of repair. This has a really high cost and pushes owners to seek other less trustworthy solutions using used components from other vehicles. Since this type of components is nowadays heavily protected, maintenance and repair outside the official car manufacturer authorized dealer poses additional risks every time a piece of hardware electronics or firmware requires reverse engineering and modification just to enable it and make it work in another vehicle.

**The Ideia** <br>
&nbsp; Design and prototype OEM hardware electronics capable to the same operation and functionality for all Volvo's with the [common chassis P2](https://en.wikipedia.org/wiki/Volvo_P2_platform), period 1998 to 2009 (S80, S60, V70 XC70, XC90), using the existing wiring on those cars (backward compatible). Instead of using closed and protected logic, it uses open hardware and open firmware hardware electronics as a direct replacement into existing* wiring in a vehicle, in particular older cars. This will facilitate repeatability and maintenance on any "repair shop" outside authorized dealers. And requires no reverse engineering and no modification to make it work in a vehicle.<br>

&nbsp; To achieve this task I will be using donor car electronics and electrical wiring I already have. This will serve as a ground base to commercialize automotive solutions using an open business logic (open hardware and open software) for other car brands and models. Including LPG systems.

<div align="center">

***"still.... even if it is not easily possible ...it will definitely going to be AWESOME running a car <br> that will meet the latest EURO emissions except on the pink slip"*** <br>
<sup> <a href="https://discordapp.com/channels/879495735912071269/937480820594208808/1203010918833721446">Discord Server of Speeduino 02-02-2024 </a> </sup>
</div>

&nbsp; Since this is an open hardware project, the main selection of choice for the operating system will be Android Auto for the main LCD screen , in the center console. Nowadays there are a plenitude of "open auto" solutions using a raspberry pi. I'll be designing the hardware electronics made to fit an SoC module, and I'll be starting with NVidia's Jetson Nano. In the following YouTube video there's a good example of a traditional media unit https://www.youtube.com/watch?v=RgbHXTHUnQw <br>

## 🟢 Open Hardware Design Considerations
&nbsp; Since these "open automotive" solutions are based on "open hardware" electronics there are some design considerations to make the electronics safer when driving and also make it simple & easy to troubleshoot, debug and repair. When deploying open solutions, one of the major requirements to have, is redundancy. This means in case of failure of a particular electronic component there's a 2nd one (or more) ready to take over the one malfunctioning. Depending on safety requirements, this type of redundancy can be implemented in the same hardware electronics installed in a particular location in a vehicle (see [hardware electronics of a Tesla car](https://www.eetimes.com/a-tesla-model-3-tear-down-after-a-hardware-retrofit/7/)), or can be in a separate hardware electronics installed on a different location in a vehicle.  
&nbsp; Another hardware design consideration is on having a separate microcontroller dedicated exclusively to CAN communication among devices installed in a vehicle and able to communicate directly to the control module's main microcontroller. By having a separate microcontroller one is minimizing the possibility of malfunction of the controller in the event of unauthorized intrusion "hacking" of the CAN bus network. To add to safety and security of all open hardware electronics proposed and available on this repository, it will use many of the functionalities, specifications and characteristics described on this ongoing scientific research paper titled "[Validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain‐like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)".   

## 🟢 Firmware Programming
The open hardware I'll be prototyping will use the ISO 15765-2 ISO-TP protocol. <br> 
There's an implementation for Arduino by Heiko Krupp (from Germany) on [this GitHub repository](https://github.com/altelch/iso-tp). Heiko's implementation required the MCP_CAN_lib from [Cory](c), and [available on this repository here](https://github.com/coryjfowler/MCP_CAN_lib). Cory has "a strong passion for electronics that wonders the spectrum from complicated FPGA designs down to blinky LED stuff". This is a fork form [
Longan Labs](https://github.com/Longan-Labs) available on the repository [Arduino_CAN_BUS_MCP2515](https://github.com/Longan-Labs/Arduino_CAN_BUS_MCP2515). Loogan Labs is located in Shenzhen and "provides open source hardware | MCU | CAN Bus dev board | electronic modules | PCS (product customization service)". [Magnus Thomé](https://github.com/MagnusThome) has a really useful ESP32 CAN project, [the RejsaCAN](https://github.com/MagnusThome/RejsaCAN-ESP32) a 3x5 centimeter small ESP32 or ESP32-S3 based board aimed at car use that he put together for his own use. The board has an onboard CAN interface and can be powered directly from the car (5-15V). It also includes the option to auto shutdown so not to drain the car battery. Finally [CL2 at University of Waterloo](https://github.com/CL2-UWaterloo) has really useful ROS libraries for autonomous driving.

All open hardware electronics made available here use [Vendor ID Programming](https://github.com/aeonSolutions/AeonLabs-WCH-Vendor-ID-Programming/tree/main). One can read more about it on the previous link above. 

**Useful libraries**
- [Implementing Software Timers](https://gist.github.com/rsms/3883774) a gist by [Rasmus](https://gist.github.com/rsms)
- [ESP32TimerInterrupt Library](https://github.com/khoih-prog/ESP32TimerInterrupt) by [Khoi Hoang](https://github.com/khoih-prog)
- [RejsaCAN-ESP32](https://github.com/MagnusThome/RejsaCAN-ESP32)
- [esp-serial-flasher](https://github.com/espressif/esp-serial-flasher) by [EspressIF](https://github.com/espressif)
- [FlashBox - Esp32 serial flasher](https://github.com/Machiel80/esp32-serial-flasher) by [View Machiel80's full-sized avatar
Machiel80](https://github.com/Machiel80)
- [espidf serial communication](https://github.com/antusystem/espidf_serial_communication) by [antusystem](https://github.com/antusystem)

To see a list of other Volvo related open projects [click here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Other-Open-Volvo-Projects).

## 🟢 What hardware electronics will be conceptualized , prototyped and tested 
&nbsp; The main objective of this project is to study the advantages of using open solutions an compare it with conventional hardware electronics solutions. In particular in regards to serviceability, maintenance and repairability and also important, in regards to personal ownership safety. While driving and while parked (thieves). 

**1st Milestone** <br>
&nbsp; The first milestone has the main objective to do a direct replacement of all proprietary hardware electronics and replace them with open hardware solutions. I'll be focusing on making solutions simple and easy to install and repair. It will include real-time remote diagnostics and repair planning assistance with detailed analysis of critical fault codes, and suggest a nearby shop for a possible repair.    

**2nd Milestone** <br>
&nbsp; The Volvo S60 from 2001 and 2009 has the correct center console for a full LCD touch panel capable of running and managing the car in all similar to a Tesla EV. In the second milestone I'll be replacing the factory Air Quality control unit and also the Car Audio in the center console by a custom made LCD screen, in particular:
- Add an [LCD screen to the center console]() to match the dimensions of the console capable of running Android Auto with software customizations

<p align="center">
   <img height="300px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_center_screen.jpg">
</p>

**3rd Milestone** <br>
&nbsp; In the third milestone I'll be replacing the factory instrument cluster dashboard unit and replace it with a custom made LCD screen for some cool 3D graphics rending , in particular:
- add an [LCD screen to the instrument cluster]() running some cool 3D graphics rendering
- make it compatible for autonomous driving modules

**4th Milestone** <br>
&nbsp; In the fourth milestone I'll be adding Autonomous driving capabilities ...
- [Obstacle detection and automatic breaking](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Obstacle-detection-and-automatic-breaking#obstacle-detection-and-automatic-breaking)
- [Autonomous Driving](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Autonomous-Driving-with-openpilot#autonomous-driving-with-openpilot)
  - [OpenPilot](https://github.com/commaai/openpilot) by [Comma.ai](http://www.comma.ai)
  - [FlowPilot](https://github.com/flowdriveai/flowpilot) by [flowdrive.ai](https://github.com/flowdriveai)

Any comments and suggestions  for improvements on the current release of the KiCad project files are greatly appreciated and welcoming. If you like this project and want faster development, prototyping and testing consider a donation or sponsoring the project. <br> &nbsp; Alternatively, one can donate all wiring, all electronics including door locks, instruments cluster, climate control, radio , mirrors, ... etc..., relay boxes and fuse boxes as well as all sensors a Volvo P2 has to help and speed up design of new open hardware electronics, prototype and testing. Send me an email to mtpsilva@gmail.com to know more. Include in the subject "open electronics for Volvo p2". 
Thank you 🙏.

<br> 

### Engine Management System (EMS)
<sup>Next: fabrication</sup>

- Electronic Control Module
  - ✓ 🟡 [Electronic Control Module](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/ECU) (ECM), in all similar to the one sold by the Australians [HalTech](https://www.haltech.com) and the well known [Speeduino](https://speeduino.com/home/) with the most recent hardware requirements capable of improving carbon emissions of the engine (spite its age).
  - ⌛ [EMS Setup & Configuration Tools](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/ECU-Diagnostics-,-programming-and-Tunning-Tablet-device)
- Electronic Throttle control module (ETM)
  - ✓ 🟡 [Bosch ETM](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/ETM) (direct replacement & factory compatible)
  - ✓ 🟡 [Bosch ETM](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/ETM) (direct factory replacement plus CAN connectivity)
  - ⌛ [Magneti Marelli ETM](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Magneti-Marelli-ETM) 
  - ⌛ [ETM Programmer](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/ETM-Programmer)

### Safety
<sup> not started </sup>
- ⌛ [Airbags control module](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Airbags-control-module)
- ⌛ [Electronic Stability Control](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Electronic-Stability-Control)
- ⌛ [Rear-view mirror](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Rear-View-Mirror)
- ⌛ [Tire pressure Monitor & Flat tire detection](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Tire-Pressure-Monitoring-System)
- ⌛ [Windshield rain sensor](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Windshield-rain-sensor)

### Instruments Cluster
<sup>Next: fabrication</sup>
  - ⌛ [Instruments cluster]() (models from 2005 and above, soon!) 
  - ⌛ [Instrument cluster](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Instruments-Cluster) (models up to 2004)
    - ⌛ [With Full LCD TFT on the 4 gauges]() 
    - with LED illumination and LCD TFT Color Display
      - ⌛ [Engine RPM Gauge](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Engine-RPM-Gauge-LED-retro-illumination-with-LCD-TFT-Display)
      - ⌛ [Speed RPM Gauge](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Speed-Gauge-LED-retro-illumination-with-LCD-TFT-Display)

  - LED illumination factory retrofit / Mod
    -  ✓ 🟡 [Fuel Gauge](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Fuel-Gauge-LED-retro-illumination)
    -  ✓ 🟡 [Temperature Gauge](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Temperature-Gauge-LED-retro-illumination)
    -  ✓ 🟡 [Engine RPM Gauge](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Engine-RPM-Gauge-LED-retro-illumination)
    -  ✓ 🟡 [Speed Gauge](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Speed-Gauge-LED-retro-illumination)

### Comfort
<sup> not started </sup>
- ⌛ [Climate Control module](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Climate-Control-Module)

### Car Media
<sup> not started </sup>
- ⌛ [Car Media Audio](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Car-Media-Audio)
- ⌛ [RTI Display](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/RTI-Display)
- ⌛ [Steering wheel controls]()

### Doors
<sup>Next: fabrication</sup>
- ⌛ [Front Doors locking](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Door-Locking)
- ⌛ [Trunk]()
- Back doors locking
  -  ✓ 🟡 [LED retro illumination factory Mod](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/LED-retro-illumination-Mod-(back-doors))

### Headlights & Backlights
<sup> not started </sup>
- ⌛ [Control electronics for the front headlights](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Front-headlights) , I'll be adding a "cargo load" sensor to automatically adjust the headlight beam angle
- ⌛ [Control electronics for the back lights](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Back-lights)


#

## 🟢 FAQ - Frequently Asked Questions
Read [here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/FAQ-‐-Frequently-Asked-Questions) the answers to the most frequent asked questions.

**Have a question to ask and in need of an answer?** <br>
You can do it here on GitHub, on the [discussions page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/discussions) , on Twitter and on LinkedIn on any of my publications about this open project. 

<br>

## 🟢 Send me your old Hardware
**Want to help this project grow faster?** Send me your Volvo's old hardware electronics so i can design better the new open hardware and make it available here for anyone to use.  To know more on how and where to send a package, send me an email to mtpsilva@gmail.com or a message on [WhatsApp +32 471 632 520](https://wa.me/32471632520).

## 🟢 Compatibility

<p align="center">
 <a href"https://www.apple.com/ios/carplay/">
<img src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/AppleCarPlay-Logo.jpg" height="50">
 </a>
<a href="https://www.android.com/intl/en_be/auto/"> 
 <img src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/android_auto_logo.jpg" height="50">
 </a>

<a href="https://csa-iot.org/all-solutions/matter/">  
 <img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/works_with_matter.png" height="50">
 </a>
<a href="https://csa-iot.org/all-solutions/matter/">  
 <img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/media/works_with_zigbee.jpg" height="50">
 </a>
</p>

## 🟢 What one additionally needs
- [USB to UART/USB TTL firmware burner for 5V and 3.3V MCUs ](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/DIY-Maker/README.md)
- [Upgradable ESP32 MCU](https://github.com/aeonSolutions/AeonLabs-Upgradable-MCU-ESP32)
  
<br />

**Get a Notification on every PCB update**

| [<img src="https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/mailing-list_orig.png" alt="" width="80">](https://www.tindie.com/stores/aeonlabs/) | You can fill in your [email here (Google form)](https://docs.google.com/forms/d/e/1FAIpQLScErMgQYRdA-umvCjvTPPrCO7Lg1QYowTxb7vfa8cTfrcPEAA/viewform?usp=pp_url) and I'll send a reminder when a new PCB prototype is made available here or a new revision for an existing PCB. Stay tuned! |
|-------------|------|

## 🟢 Useful utilities
- [Voltage drop online calculator](https://www.calculator.net/voltage-drop-calculator.html)
- [AWG copper wire gauge Table](https://www.powerstream.com/Wire_Size.htm)
- [Electronic Wiring Diagram (EWD) of Volvo Car Corporation](https://qclt.com/html/volvo_ewd_us_eng/)
- [Electric & electronic connectors for Vehicles](https://www.yqwakan.com) 

## 🟢 Automotive Components Stores
- [YUEQING HAIDIE ELECTRIC CO.,LTD](https://www.yqwakan.com)

🔴

</div>
