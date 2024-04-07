[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>   [Engine Sensors](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Engine-Sensors)  >>  O2 sensor (lambda sensor)

<div align="justify">

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last update 07-04-2024
</div>

# O2 sensor (lambda sensor)
<sup>mandatory, minimum 1, recommended 2<sup>

How 5-Wire Sensors Work: https://wbo2.com/lsu/lsuworks.htm <br>
Wideband lambda sensor control shield for Arduino: https://controlduino.com/lambda-shield-01s00v00/

<p align="center">
   <img height="250px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_catalist_sensor_signal.png"> <br>
   Sensor waveform output
</p>

## After the catalytic converter

<p align="center">
   <img height="300px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_schematic_lambda_sensor_2_connector.png"> 
</p>

### Connector pinout

| PIN | Function |                  |
|-----|----------|------------------|
|  1  |          |  Black           |
|  2  |          |  Light gray      |
|  3  |          |  Green           |
|  4  |          |  Green w/ brown  |

<sup> PIN from left to right</sup>

## Before the catalytic converter

<p align="center">
   <img height="300px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_schematic_lambda_sensor_connector.png"> 
</p>

### Connector Pinout

|   PIN   | Function |                  |
|---------|----------|------------------|
|  ROW 1  |          |                  |
|  1      |          | green w/ black   |
|  2      |          | green w/ brown   |
|  3      |          | yellow           |
|  ROW 2  |          |                  |
|  4      |          |  blue w/ black   |
|  5      |          |  white           |
|  6      |          |  green w/ red    |

<sup> PIN from left to right</sup>
</div>