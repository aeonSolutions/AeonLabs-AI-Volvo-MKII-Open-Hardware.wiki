<p align="center">
   <img height="100%" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/iced_volvo.jpg">
</p>

[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  Firmware Programming

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last change 02-03-2024
</div>

# Firmware Programming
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
- [ProtoCentral AF4490/AFE4400 based PPG/SpO2/HR shield for Arduino](https://github.com/Protocentral/protocentral-afe4490-arduino) by [Protocentral](https://github.com/Protocentral)

To see a list of other Volvo related open projects [click here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Other-Open-Volvo-Projects).

## 🟢 What one additionally needs
- [USB to UART/USB TTL firmware burner for 5V and 3.3V MCUs ](https://github.com/aeonSolutions/PCB-Prototyping-Catalogue/blob/main/DIY-Maker/README.md)
- [Upgradable ESP32 MCU](https://github.com/aeonSolutions/AeonLabs-Upgradable-MCU-ESP32)

## Other projects
- [CANBus Traffic Anomaly Detection with LSTM and Autoencoders](https://github.com/nhorro/can-anomaly-detection) by [Nicolás Eduardo Horro](https://github.com/nhorro)
- [VolvoP2_CAN](https://github.com/martonn98/VolvoP2_CAN) by [martonn98](https://github.com/martonn98) from Budapest 
- [OBD9141](https://github.com/iwanders/OBD9141) by [Ivor Wanders](https://github.com/iwanders) 

<br>
