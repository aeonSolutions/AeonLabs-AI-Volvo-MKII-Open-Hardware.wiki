[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>    Wiring, Fuse Boxes and Relay Diagrams  >>  Trunk Lid Wiring harness

<div align="justify">

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last update 23-04-2024
</div>

<p align="center">
   <img width="70%" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_trunk_lid_wiring_harness.png">
<br>
<sup> Figure 1 - Factory original wire hardness for the trunk lid (see <a href="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/tree/main/Documentation">wiring diagrams manual</a>, page 120) </sup>
</p>


<br>

### Trunk Wiring Connectors Pinout
The Wiring has 3 light gray connectors: 2x with 4-pin and 1x with 10-pin. 

#### 4-pin male connector to trunk button and license plate lights 
| PIN |            Function           |  Wire colors            | connected to (wire color) |
|-----|-------------------------------|-------------------------|---------------------------|
|  1  |       +5V DC Trunk Button     |   Blue w/ Brown stripe  |          Yellow           |
|  2  | +12V DC License plate lights  |   1x light gray         |  2x light gray            |
|  3  |         DC Ground             |   Black                 |  Black                    | 
|  4  |                  #            |                         |                           |

<sup> PIN from top left to bottom right</sup>

#### 4-pin female connector to trunk lock  
| PIN |            Function           |  Wire colors                  | connected to (wire color) |
|-----|-------------------------------|-------------------------------|---------------------------|
|  1  |                               |   Brown w/ red stripe         |  Blue w/ brown stripe     |
|  2  |                               |   light gray  w/ white stripe |  purple w/ black stripe   |
|  3  |         #                     |                               |                           | 
|  4  |       Ground                  | Black +  Black w/ blue stripe | Orange + Black            |

<br>

#### 10-pin male connector to main rear wiring  
| PIN |            Function           |  Wire colors                  | connected to        |      wire colors        |
|-----|-------------------------------|-------------------------------|---------------------|-------------------------|
|  1  |                               | Brown w/ red stripe           |   Trunk lock        |  blue w/ brown stripe   |
|  2  |            #                  |                               |                     |                         |
|  3  |                               |  light gray w/ white stripe   |   Trunk Lock        |  purple w/ black stripe |
|  4  |           #                   |                               |                     |                         |
|  5  |           #                   |                               |                     |                         |
|  6  |          #                    |                               |                     |                         |
|  7  |          +12V DC              | light gray                    |  License Plate      | light gray              |
|  8  |          +5V DC               | brown w/ blue stripe          |  Trunk Button       | Yellow                  |
|  9  |          #                    |                               |                     |                         |
|  10 |         GND                   |  black w/ blue stripe         | Trunk lock & Button |   Black                 |


#### main rear wiring 10-pin female connector   
| PIN |            Function           |  Wire colors                  | connected to        |      wire colors            | REM PIN  | connected to |
|-----|-------------------------------|-------------------------------|---------------------|-----------------------------|----------|--------------|
|  1  |                               | pink                          |   Trunk lock        |  brown w/ red stripe        |          |  14-pin light gray male connector - front right-side wiring             |
|  2  |            #                  |                               |                     |                             |          |              |
|  3  |                               |  light gray w/ white stripe   |   Trunk Lock        |  light gray w/ white stripe |   [RM20](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Luggage-Compartment-Relay-Box-(2001‐2004))       |              |
|  4  |           #                   |                               |                     |                             |          |              |
|  5  |           #                   |                               |                     |                             |          |              |
|  6  |          #                    |                               |                     |                             |          |              |
|  7  |   +12V DC                     | light gray                    |  License Plate      | light gray                  |  [RSH6](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Luggage-Compartment-Relay-Box-(2001‐2004))        |              |
|  8  |       +5V DC                  | blue                          |  Trunk Button       | brown w/ blue stripe        |   [D7](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/REM-Connector-Pinout)     |              |
|  9  |          #                    |                               |                     |                             |          |              |
|  10 |         GND                   |  black                        | Trunk lock & Button | Black w/ white stripe       |          |   chassis ground           |


</div>