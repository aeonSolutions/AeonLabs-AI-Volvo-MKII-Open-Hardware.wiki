[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  [Rear Electronic Module (REM)](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Rear-Electronic-Module-(REM))  >>  Revision history of the OPEN REM

<div align="justify">

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last update 23-04-2024
</div>

**[revision 05-2024](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20OPEN%20ECU)** <br>
&nbsp; The main REM microcontroller is the [EspressIF Systems](https://www.espressif.com) [ESP32 S3 microcontroller](https://www.espressif.com/en/products/socs/esp32-s3) a dual core Xtensa LX7 Core Processor running at 240MHz with 512Kb RAM and of 8MB PSRAM. This is the main MCU that is responsible for doing real-time engine management of a vehicle. This hardware revision is a totally new PCB design and a direct replacement of the factory REM found on P2 Volvos. Currently is being fabricated the first prototype boards for later testing. 

Another important feature of this hardware electronics is the personal "CAR KEY". This is a customizable and programmable nano sim card that has stored a custom token access key up to 256 bytes. This access key is also present on any other module of the car and is constantly verified and checked for changes. Any unauthorized change disables running of the car.