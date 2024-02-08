[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  Other Open Volvo Projects

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a>  <br>
Last change 08-02-2024
</div>

# Other Open Volvo Projects

**[Volve]()** by [Luuk Esselbrugge](https://github.com/LuukEsselbrugge) <br>
Volvo CAN BUS extender based on ESP32. This code is experimental and contains experimental functionality in the "data and command" serial commands. For example getting speed, rpm or sending car unlock commands might not function as intended on your Volvo right now.

**[Volvo-CAN-Gauge](https://github.com/evy0311/Volvo-CAN-Gauge)** by [Evan Horsley](https://github.com/evy0311) <br>
Reverse engineering the Volvo VIDA protocol to gather diagnostic information not available via OBD2 on Volvo cars. Modified by evy0311 and started by Alfaa123.

**[Volvo-CAN-Gauge](https://github.com/Alfaa123/Volvo-CAN-Gauge)** by [Alexander Elder](https://github.com/Alfaa123) <br>
Reverse engineering the Volvo VIDA protocol to gather diagnostic information not available via OBD2 on Volvo cars.

**[Volvo CANBUS tinkering](http://www.stevediraddo.com/2019/01/13/volvo-canbus-tinkering/)** by [Steve's Inventions](http://www.stevediraddo.com/) <br>

**[The CAN network on a Volvo – part three – request message format](https://waal70blog.wordpress.com/2015/12/02/the-can-network-on-a-volvo-part-three-message-interpretation/)** by []() <br>
There are basically two main types of messages: requests and responses. This post will zoom in on request message. And I introduce a new module ID, 000FFFFE. This, in my car, is the generic ID for sending and receiving diagnostic messages, so the ID you will use to query your car on sensor values and other parameters. Very useful, and most likely the ID you will be using most.

**[S60CAN](https://github.com/waal70/S60CAN)** by [André](https://github.com/waal70) <br>
An adaptation of SardineCAN: The code-base for this is in github.com/hackingvolvo, thanks to Olaf @ hackingvolvo.blogspot.com. The reason I started this version is because of the DPF (soot filter) and regeneration issues. The goal is to provide the driver with a simple feedback whenever the car is regenerating its DPF. The driver can then make the decision to keep on driving and let the process finish, or to cut the process short and run the risk of eventually getting messages such as: "Emissions problem. Service required" "DPF full. Regeneration required"

**[Volvo-VIDA](https://github.com/Tigo2000/Volvo-VIDA)** by [Tigo](https://github.com/Tigo2000/Volvo-VIDA) <br>
Reverse engineering Volvo VIDA for retrieving information from the CAN-bus. With the files in this repository, a lot of information buried deep inside VIDA can be easily exported. It's also possible to read Diagnostic Trouble Codes (DTCs)!

**[SardineCAN-Arduino](https://github.com/hackingvolvo/SardineCAN-Arduino)** by [Olaf](https://github.com/hackingvolvo) <br>
This is Sardine CAN, an open source J2534 device, which makes it possible to connect various diagnostic programs (eg. VIDA from Volvo) to your car.

**[SardineCAN-Win32](https://github.com/hackingvolvo/SardineCAN-Win32)** by [Olaf](https://github.com/hackingvolvo) <br>
This is Sardine CAN, an open source J2534 device, which makes it possible to connect various diagnostic programs (eg. VIDA from Volvo) to your car.

**[OpenEFI-Tuner](https://github.com/Churrosoft/OpenEFI-Tuner)** by [Churrosoft](https://github.com/Churrosoft)