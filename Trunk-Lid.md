[Main Page](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki)  >>  Trunk Lid
<div align="justify">

<div align="right">
 <a href="https://github-com.translate.goog/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki?_x_tr_sl=en&_x_tr_tl=pt&_x_tr_hl=en&_x_tr_pto=wapp">Change language</a> <br>
Last update 23-04-2024
</div>

<p align="center">
   <img height="300" src="https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/blob/main/media/volvo_s60_schematic_license_plate_trunk_lid_connector.png"> 
</p>

### Connector Pinout
The Trunk locking Buuton and license plate lights use a 4-pin light gray female connector. See also the Trunk wiring below.
 
| PIN |            Function           |  Wire colors            | connected to (wire color) |
|-----|-------------------------------|-------------------------|---------------------------|
|  1  |       +5V DC Trunk Button     |   yellow                |  Blue w/ Brown stripe     |
|  2  | +12V DC License plate lights  |   2x light gray         |  1x light gray            |
|  3  |         DC Ground             |   Black                 |  Black                    | 
|  4  |                  #            |                         |                           |

<sup> PIN from top left to bottom right</sup>

<br>

The Trunk locking uses a 4-pin light gray male connector. See also the Trunk wiring below.
 
| PIN |            Function           |  Wire colors                  | connected to (wire color)     |
|-----|-------------------------------|-------------------------------|-------------------------------|
|  1  |                               |     Blue w/ brown stripe      |  Brown w/ red stripe          |
|  2  |                               |    purple w/ black stripe     | light gray  w/ white stripe   |
|  3  |         #                     |                               |                               | 
|  4  |       Ground                  |   Orange + Black              | Black +  Black w/ blue stripe |

<sup> PIN from top left to bottom right</sup>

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
|  7  |                               | light gray                    |  License Plate      | light gray              |
|  8  |                               | brown w/ blue stripe          |  Trunk Button       | Yellow                  |
|  9  |          #                    |                               |                     |                         |
|  10 |                               |  black w/ blue stripe         | Trunk lock & Button |   Black                 |


#### main rear wiring 10-pin female connector   
| PIN |            Function           |  Wire colors                  | connected to        |      wire colors            | REM PIN  | connected to |
|-----|-------------------------------|-------------------------------|---------------------|-----------------------------|----------|--------------|
|  1  |                               | pink                          |   Trunk lock        |  brown w/ red stripe        |          |  14-pin light gray male connector - front wiring             |
|  2  |            #                  |                               |                     |                             |          |              |
|  3  |                               |  light gray w/ white stripe   |   Trunk Lock        |  light gray w/ white stripe |   [RM20](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Luggage-Compartment-Relay-Box-(2001‐2004))       |              |
|  4  |           #                   |                               |                     |                             |          |              |
|  5  |           #                   |                               |                     |                             |          |              |
|  6  |          #                    |                               |                     |                             |          |              |
|  7  |                               | light gray                    |  License Plate      | light gray                  |  [RSH6](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/Luggage-Compartment-Relay-Box-(2001‐2004))        |              |
|  8  |                               | blue                          |  Trunk Button       | brown w/ blue stripe        |   [D7](https://github.com/aeonSolutions/AeonLabs-AI-Volvo-MKII-Open-Hardware/wiki/REM-Connector-Pinout)     |              |
|  9  |          #                    |                               |                     |                             |          |              |
|  10 |                               |  black                        | Trunk lock & Button | Black w/ white stripe       |          |   chassis ground           |

</div>