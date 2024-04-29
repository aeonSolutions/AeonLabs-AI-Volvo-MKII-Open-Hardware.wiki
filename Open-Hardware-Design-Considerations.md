<p align="center">
   <img height="100%" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/iced_volvo.jpg">
</p>

[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  Open Hardware Design Considerations

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last change 11-02-2024
</div>

# Open Hardware Design Considerations
&nbsp; Since these "open automotive" solutions are based on "open hardware" electronics there are some design considerations to make the electronics safer when driving and also make it simple & easy to troubleshoot, debug and repair. When deploying open solutions, one of the major requirements to have, is redundancy. This means in case of failure of a particular electronic component there's a 2nd one (or more) ready to take over the one malfunctioning. Depending on safety requirements, this type of redundancy can be implemented in the same hardware electronics installed in a particular location in a vehicle (see [hardware electronics of a Tesla car](https://www.eetimes.com/a-tesla-model-3-tear-down-after-a-hardware-retrofit/7/)), or can be in a separate hardware electronics installed on a different location in a vehicle.  

&nbsp; Another hardware design consideration is on having a separate microcontroller dedicated exclusively to CAN communication among devices installed in a vehicle and able to communicate directly to the control module's main microcontroller. By having a separate microcontroller one is minimizing the possibility of malfunction of the controller in the event of unauthorized intrusion "hacking" of the CAN bus network. To add to safety and security of all open hardware electronics proposed and available on this repository, it will use many of the functionalities, specifications and characteristics described on this ongoing scientific research paper titled "[Validation of Experimental Data Origins: A Swarm of DAQ devices able to Deliver Unique Experimental Data using Blockchain‐like Fingerprint ID to a Data Repository](https://github.com/aeonSolutions/openScience-Smart-DAQ-to-Upload-Live-Experimental-Data-to-a-Data-Repository/wiki/Validation-of-Experimental-Data-Origins:-A-Swarm-of-DAQ-devices-able-to-Deliver-Unique-Experimental-Data-using-Blockchain‐like-Fingerprint-ID-to-a-Data-Repository)".   

## 🟢 Automotive Components Stores
- [YUEQING HAIDIE ELECTRIC CO.,LTD](https://www.yqwakan.com)

## 🟢 Useful utilities
- [Voltage drop online calculator](https://www.calculator.net/voltage-drop-calculator.html)
- [AWG copper wire gauge Table](https://www.powerstream.com/Wire_Size.htm)
- [Electronic Wiring Diagram (EWD) of Volvo Car Corporation](https://qclt.com/html/volvo_ewd_us_eng/)
- [Electric & electronic connectors for Vehicles](https://www.yqwakan.com) 