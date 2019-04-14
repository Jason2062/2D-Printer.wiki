Welcome to the 2D-Printer wiki!

# Introduction
This project is a realtime writing machine, which enable user to write information remotely. This design controls the movement of the pen on the x and y axes through two stepping motors and the up and down movement of the pen through a servo motor. This Wiki page details how to recreate the machine.<br> 



![whole view](https://github.com/Jason2062/2D-Printer/blob/master/Images/whole%20view.jpg)








# Hardware Design
## Bill of Material
### BOM for 2D Printer
| component | Description | Quantity | Supplier |
|:---------:|:-----------:|:--------:|:--------:|
| [NEMA-17](https://github.com/Jason2062/2D-Printer/blob/master/Component%20Datasheets/NEMA-17%20Datasheet.pdf "NEMA-17 Datasheet") | [Stepper motor](http://blog.inventables.com/p/stepper-motors.html "Introduction of stepper motor") | 2 | [onecall MC02060](https://onecall.farnell.com/adafruit/324/stepper-motor-200-step-12vdc/dp/MC02060?st=NEMA%2017 "Purchase link") |
| [SG90](https://github.com/Jason2062/2D-Printer/blob/master/Component%20Datasheets/SG90%20Servo%20Motor%20Datasheet.pdf "SG90 Datasheet") | [Micro servo motor](https://components101.com/servo-motor-basics-pinout-datasheet "Introduction of servo motor") | 1 | [eBay](https://www.ebay.com/itm/9G-SG90-MICRO-SERVO-MOTOR-RC-ROBOT-HELICOPTER-AIRPLANE-CONTROL-CAR-BOAT/223460105539?epid=2219686315&hash=item3407429d43:g:cWkAAOSwY7lcmID8&frcectupt=true "Purchase link") |
|Stepper motor coupler|Flexible shaft couplings 5mm to 8mm stepper motor coupler aluminium alloy joint connector| 2| [Amazon](https://www.amazon.co.uk/UEETEK-Flexible-Couplings-Aluminum-Connector/dp/B074P45W4L/ref=sr_1_3?crid=1P9MDVVWR043V&keywords=3d+printer+coupler&qid=1555150751&s=gateway&sprefix=3d+printer+coupl%2Caps%2C152&sr=8-3 "Purchase link")|
|Screw rod| 200mm 3D printer T8-2 8mm lead threaded screw rod linear rail bar shaft| 2 |[Amazon](https://www.amazon.co.uk/Screw-200mm-Printer-Threaded-Linear/dp/B06W51X3QC/ref=sr_1_5?crid=3FK26DV30PCH1&keywords=3d+printer+screw+rod&qid=1555150849&s=gateway&sprefix=3d+printer+screw+r%2Caps%2C145&sr=8-5 "Purchase link")|
|Brass nut| Dia 22mm Brass 8mm 4-Start Flange Nut for CNC 3D Printer Rod Lead Screw|4|[Amazon](https://www.amazon.co.uk/Brass-4-Start-Flange-Printer-Screw/dp/B06X3R7YLX/ref=sr_1_fkmrnull_2?keywords=6+pcs+dia+22mm+brass&qid=1555152468&s=gateway&sr=8-2-fkmrnull "purchase link")| 
|M8 hexagon nut| Toolcraft Hexagon Nuts DIN 934 Galvanised Steel 8 M8 |4|[Rapid 51-3428](https://www.rapidonline.com/toolcraft-hexagon-nuts-din-934-galvanised-steel-8-m8-pack-of-50-51-3428 "Purchase link") |
|Stainless steel solid rod|250mm*5mm|2||
| [Type ①②③④ acrylic board](https://github.com/Jason2062/2D-Printer/blob/master/Component%20Datasheets/acrylic%20board%20Datasheet.pdf "Acrylic board Datasheet")|The corresponding size and quantity can be found in datasheet  |10||


### BOM for PCB
| component | Description | Quantity | Supplier |
|:---------:|:-----------:|:--------:|:--------:|
| [L293DNE](https://github.com/Jason2062/2D-Printer/blob/master/Component%20Datasheets/L293%20Datasheet.pdf "L293 Datasheet") | Quadruple high current half-H driver | 2 | [onecall 1470423](https://onecall.farnell.com/texas-instruments/l293dne/ic-driver-peripheral-dual-36v/dp/1470423 "Purchase link")|
| [CTB0500/2](https://github.com/Jason2062/2D-Printer/blob/master/Component%20Datasheets/CTB05002%20Datasheet.pdf "CTB0500/2 Datasheet") | 2 way 14 A low profile interlocking terminal block |5| [Rapid 21-1540](https://www.rapidonline.com/Catalogue/Search?Query=21%201540 "Purchase link")|
|[CTB0500/3](https://github.com/Jason2062/2D-Printer/blob/master/Component%20Datasheets/CTB05003%20Datasheet.pdf "CTB0500/3 Datasheet")|3 way 14A low profile interlocking terminal block |1|[Rapid 21-1545](https://www.rapidonline.com/Catalogue/Search?Query=CamdenBoss%203%20Way%2014A%20Low%20Profile%20Terminal%20Block%205mm%20Pitch "Purchase link")|
| [M20-6102045](https://github.com/Jason2062/2D-Printer/blob/master/Component%20Datasheets/M20-6102045%20Datasheet.pdf "M20-6102045 Datasheet") | 2.54mm pitch PC/104 40 connectors | 1 | [Farnell 1569230](https://uk.farnell.com/harwin/m20-6102045/socket-pc-104-stackthru-40way/dp/1569230?ost=1569230&ddkey=https%3Aen-GB%2FElement14_United_Kingdom%2Fsearch "Purchase link") |
|[10ML100MEFC6.3X5](https://github.com/Jason2062/2D-Printer/blob/master/Component%20Datasheets/10ML100MEFC6.3X5%20%20%20Datasheet.pdf "10ML100MEFC6.3X5 Datasheet")|Electrolytic Capacitor, Miniature, 100 µF, 10 V, ML Series, ± 20%, Radial Leaded, 6.3 mm |1|[Farnell 8126160](https://uk.farnell.com/rubycon/10ml100mefc6-3x5/cap-100-f-10v-20/dp/8126160?st=100uf "Purchase link")|

## Wiring Diagram
![wiring diagram](https://github.com/Jason2062/2D-Printer/blob/master/Images/wiring%20diagram.svg)


<table>
<th>Servo Motor Control
</th>
<th>Motor Driver Board Control</th>
<th>Stepper Motor Control</th>

<tr>
<td valign="top">
<table border="1"  cellspacing="0" cellpadding="5px" align="center">
<tr>
<td>Raspberry Pi</td>
<td>Servo Motor</td>
</tr>
<tr>
<td>Pin4(Power)</td>
<td>5V</td>
</tr>
<tr><td>Pin12(GPIO1)</td><td>Signal</td></tr>
<tr><td>Pin20(Ground)</td><td>Ground</td></tr>
</table>
</td>
<td>
<table border="1"  cellspacing="0" cellpadding="5px" align="center">
<tr>
<td>Raspberry Pi</td>
<td>L293D Drive Board</td>
</tr>
<tr>
<td>Pin31(GPIO22)/Pin32(GPIO26)</td>
<td>Pin2(1A)</td>
</tr>
<tr><td>Pin33(GPIO23)/Pin36(GPIO27)</td><td>Pin7(2A)</td></tr>
<tr><td>Pin35(GPIO24)/Pin38(GPIO28)</td><td>Pin10(3A)</td></tr>
<tr><td>Pin37(GPIO25)/Pin40(GPIO29)</td><td>pin15(4A)</td></tr>
</table>
</td>
<td>
<table border="1"  cellspacing="0" cellpadding="5px" align="center">
<tr>
<td>L293D Drive Board</td>
<td>Stepper Motor</td>
</tr>
<tr>
<td>pin3(1A)</td>
<td>Red</td>
</tr>
<tr><td>Pin6(2A)</td><td>Green</td></tr>
<tr><td>Pin11(3A)</td><td>Yellow</td></tr>
<tr><td>Pin14(4A)</td><td>Gray</td></tr>
</table>
</td>
</tr>
</table>

<div align=center><img src="https://github.com/Jason2062/2D-Printer/blob/master/Images/Raspberry%20Pi%20GPIO%20Header.png"/></div>


## PCB Design
![PCB](https://github.com/Jason2062/2D-Printer/blob/master/Images/PCB.jpg)
This 83mm*75mm double sided PCB is manufactured at University of Glasgow. There has some difficulties in the soldering process. All the files required to recreate this PCB can be found in [PCB design folder](https://github.com/Jason2062/2D-Printer/tree/master/PCB%20design) of this repository. <br> 


# Evaluation 
## Software Evaluation
- In this design, different motor driving threads are triggered by the comparison result of current coordinates and previous coordinates.  This method minimizes system latency. But each thread requires 40ms runtime. During this time, the comparison of the coordinates is still in progress, but the motor is not driven. This means that the effective coordinates sampling interval is 40ms. During this interval, the mouse moves too fast or too slow will cause the pattern on the screen to be different from the pattern on the paper.<br> 
+ In the future improvement, there are two kinds of schemes to consider: 
  1. limit the moving speed of the mouse or increase the driving voltage so that the mouse moving speed can match the stepper motor speed.<br> 
  2. Rewrite the code architecture. By storing the coordinates value to simulate the mouse move path. Then control the motor. This approach has a huge impact on real time and brings higher latency.



## Hardware Evaluation
- This design uses 9V battery power supply, during actual operation, the battery voltage reduces very fast. The voltage drop has a great effect on the operation of the printer. In the subsequent designs, the addition of a voltage regulator module will be considered and the circuit should be improved to help the program dive the motor. 
+ The current structure of the pen holder cannot guarantee the writing quality. The writing quality is highly dependent on the level of desktop flatness. Future improvements in the holder structure is needed. 
- In the future, bearings can be used to stabilize the screw rods to reduce the swing of the rods and make the operation of the motors more stable

# Team Coordination
* Wei Zhang - Hardware and software designer
* Honghao Wang - Researcher and film editor
* Huanyu Zhang - GitHub maintainer and material purchaser<br> 

<div align=center><img src="https://github.com/Jason2062/2D-Printer/blob/master/Images/Gantt%20Chart.png"/></div> 

# Social Media
* [YouTube Channel](https://www.youtube.com/channel/UCkckUoxaxPqnD9tqDzGaDfA?view_as=subscriber)



