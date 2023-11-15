[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  Door Locking

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last update 15-11-2023
</div>

# Door Locking

&nbsp; To run the door locking electronics and engine management I'll be using [EspressIF Systems](https://www.espressif.com) [ESP32 C3 microcontroller](https://www.espressif.com/en/products/socs/esp32-c3) a single core Xtensa LX7 Core Processor running at 160MHz with 512Kb RAM. This MCU has wireless radio capabilities that are disabled on the hardware electronics itself for safety concerns. Instead, the hardware include an extra chip for wireless connectivity with a key fob or a mobile app on a smartphone. <br>

<p align="center">
   <img height="300" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_master_door_lock.jpg">
</p>

**Safety against theft** <br>
&nbsp; In regards to safety against theft the electronics will include a cryptographic IC that will be used to match the car owner VIN number and with all other open hardware electronic components installed on a vehicle. In practical terms this means, in the event of theft, to make a specific open hardware work on another vehicle, it will require replacement of the main microcontroller processing unit without the need of specialized tools and equipment. <br>
&nbsp; Another key open hardware characteristic is on how the door looking system is connected to all other systems in a vehicle. To mitigate theft by key fob cloning the door locking system runs on a separate power line, with its own rechargeable battery, and independent from all other systems. In everyday usage, nothing changes when a driver wants to open their vehicle, using a simple key fob or a more sophisticated mobile app on their smartphone. What changes is the maximum wireless range a car key can have to turn the engine on, that is reduce to a maximum of 10cm of wireless range, well inside the interior of a vehicle and physical dimensions.    


