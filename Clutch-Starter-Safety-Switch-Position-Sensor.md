[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  [ECU](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/ECU)  >>  Clutch Starter Safety Switch Position Sensor

<div align="justify">

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last update 17-02-2024
</div>

# Clutch Starter Safety Switch Position Sensor
This is a +5V, 2-wire sensor. 
This +5V sensor is used to measure linear or rotary displacement in various applications. For manual transmissions, it is used for the clutch position on the master cylinder or the clutch release bearing. It can also be used at the gearshift lever to detect all gears' positions.  

<p align="center">
   <img width="40%" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/clutch_sensor.png">
   <img width="40%" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_p2_clutch_position_sensor_dissasembled.jpg">
<br>
<sup> Figure 1- Clutch Position Sensor (Factory Orignal)</sup>
</p><br>

**Wiring pinout** <br>

|        (term 1)           |          (term 2)          |
|---------------------------|----------------------------|
|         Brown             |            Black  B        |



## Hardware Electronics
**Status:** PCB Design  >> <sup> PCB fabrication >> Component assembly >> Testing</sup> <br>

The factory's original sensor is infamous for wearing overtime resulting in poor functioning of the overall electronics of a P2 Volvo car causing frequent error messages. This is one of a total of 3 sensors P2 cars suffer from abnormal wear and poor performance (the ETM and the Accelerator pedal are the other 2). **The solution prototyped will solve this annoying problem definitely**. 

<p align="center">
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_p2_clutch_position_carbon_sensor_exposed.jpg"> <br>
<sup> Figure 2 - The carbon-based sensor found on the factory's original clutch position sensor</sup>
</p>

The hardware electronic being designed and prototyped is for a direct replacement of the carbon-based sensor inside the "Clutch Starter Safety Switch" with a laser position sensor the [VL8160X](https://www.st.com/resource/en/datasheet/vl6180.pdf) from [ST Microelectronics](https://www.st.com/content/st_com/en.html). 

<p align="center">
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_p2_clutcg_lidar_sensor_pcb_front.png"> 
   <img height="150px" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_p2_clutcg_lidar_sensor_pcb_back.png"> <br>
<sup> Figure 3 - The replacement LIDAR Sensor</sup>
</p>


</div>