[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  [ECU](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/ECU) >> OPEN ECU Hardware Specifications

<div align="justify">

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last update 12-12-2023
</div>

# OPEN ECU Hardware Specifications
This page describes all hardware specifications for the 12-2023 revision. To goto to the Smart DAQ repository where the KiCad Files are, click [here](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/KiCad%20OPEN%20ECU).

- QFN Xtensa LX7 Single Core Processor running up to 160MHz
  - RISC V ultra-low power co-processor
  - 400Kb RAM
  - 4MB PSRAM;
  - wireless connectivity disabled on the hardware;

<br>

- Authentication & Security:
  - SOIC-8 ATSHA204A SHA-256 high-security hardware authentication IC for secure and unique experimental data exchange

<br>

- Power management
  - DFN-6 AUR9718/ST1S09 high efficiency step-down 3.3V 1.5A DC converter;

<br>

- Onboard sensors:
  - BMP280 Atmospheric Pressure Sensor
  - ENS160 TrueVOC sensor;
  - DFN-8 AHT20; temperature sensor with a precision of 0.1 C;
  - DFN-8 AHT20 humidity sensor;
  - LGA-14 LSM6DS3 a 6-axis accelerometer and gyroscope;

<br>

- Connectivity
  - CAN BUS
  - USB-C serial communication, standard 5.0V DC USB-C connector, max 1A
  - Serial UART communication
