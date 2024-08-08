[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  [ECU](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/ECU)  >>  Revision history of the OPEN ECU

<div align="justify">

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last update 08-08-2024
</div>

**[revision 10-2024](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20OPEN%20ECU)**
- Added DC-DC power Isolation
- ..

**[revision 03-2024](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20OPEN%20ECU)** <br>
&nbsp; The main EMS microcontroller is the [EspressIF Systems](https://www.espressif.com) [ESP32 S3 microcontroller](https://www.espressif.com/en/products/socs/esp32-s3) a dual core Xtensa LX7 Core Processor running at 240MHz with 512Kb RAM and of 8MB PSRAM. This is the main MCU that is responsible to do real-time engine management of a vehicle. This hardware revision will be made to fit engines with up to 12 cylinders with an option to run bi-fuel systems such as LPG, each with its own engine map configuration. This hardware revision is a totally new PCB design and a direct replacement of factory ECus found on P2 Volvos. Currently is being fabricated the first prototype boards for later being tested. <br>

**[revision 12-2023](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20OPEN%20ECU)** <br>
&nbsp; To design the very first revision (12-2023) for my open hardware electronics ECU I'll be using what is already available on the open communities in particular the Speeduino project (see its GitHub repository [here](https://github.com/noisymime/speeduino/)). Their open hardware ECU solution is a flexible, fully featured Engine Management System (EMS aka ECU) based on the low-cost and open source [Arduino platform](https://www.arduino.cc). It provides the hardware, firmware, and software components that make up an engine management system, all provided under open licenses. With over 1000 installations, Speeduino has matured into a product that meets the needs of the hobbyist and enthusiast community without driving prices to the levels of traditional aftermarket ECUs.

&nbsp; The main MCU, the [MK64FX512VMD12](https://www.nxp.com/products/processors-and-microcontrollers/arm-microcontrollers/general-purpose-mcus/k-series-arm-cortex-m4/k6x-ethernet/kinetis-k64-120-mhz-256-kb-sram-microcontrollers-mcus-based-on-arm-cortex-m4-core:K64_120) from NXP, is a Kinetis® K64 MCU,  Based on Arm® Cortex®-M4 Core, running at 120 MHz and it has 256KB of SRAM (also found on the [Teensy 3.5](https://www.pjrc.com/store/teensy35.html)). This is the main MCU that is responsible to do real-time engine management of a vehicle. The first hardware revision will be made to fit engines with up to 8 cylinders with an option to run bi-fuel systems such as LPG, each with its engine map configuration. This hardware revision was replaced by revision 03-2024 and it was never tested, however, it is almost a duplicate of the DropBear ECU by Speeduino. It is now available on the [KiCad OPEN ECU](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20OPEN%20ECU) Folder for anyone to download and use on their projects. <br>

</div>