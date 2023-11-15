[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  Electronic Stability Control

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last change 15-11-2023
</div>

# Electronic Stability Control

Electronic Stability Control (ESC) helps the driver to avoid skidding and improves the car's traction. The driver display shows this symbol when the system is engaged. Braking from the system may be heard as a pulsing sound, and the car may accelerate more slowly than expected when applying the throttle.

<p align="center">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_steering_angle.jpg">
   <img height="200" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_yaw_sensor.jpg">
</p>

&nbsp; To run the main electronics for Electronic Stability Control I'll be using [EspressIF Systems](https://www.espressif.com) [ESP32 S3 microcontroller](https://www.espressif.com/en/products/socs/esp32-s3) a dual core Xtensa LX7 Core Processors running at 240MHz with 512Kb RAM and of 16MB PSRAM. This MCU has wireless radio capabilities that are disabled on the hardware electronics itself for safety concerns. 