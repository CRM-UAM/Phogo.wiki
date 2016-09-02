**So you want to build your own Phogo robot? Here is how!**

First you need to get the following parts:
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/1_all_parts_2.jpg)  

1. 3D-printed Phogo robot chassis ([STL](https://raw.githubusercontent.com/CRM-UAM/Phogo/master/3D_design/phogo.stl), right-click->save as)
2. 3D-printed pen holder ([STL](https://github.com/CRM-UAM/Phogo/raw/master/3D_design/pen_holder.stl), right-click->save as)
3. 3D-printed pair of wheels ([STL](https://github.com/CRM-UAM/Phogo/raw/master/3D_design/wheel.stl), right-click->save as), and rubber tire (O-ring, [get them here](http://www.ebay.com/sch/i.html?_nkw=o+ring+40mm), ~$1 both)
4. Ultrasound distance sensor (HC-SR04 or similar, [get it here](http://www.ebay.com/sch/i.html?_nkw=HC-SR04)) ~$3
5. Gyroscope module (MPU6050, [get it here](http://www.ebay.com/sch/i.html?_nkw=mpu-6050)) ~$3
6. "bq ZUM" or "bq ZUM core" controller board (Arduino with bluetooth and 3Amp power supply) ([get it here](https://www.pccomponentes.com/bq-zum-core-placa-arduino)) ~$40
7. Screws, nuts and spacers to hold the controller board ~$1
8. Battery and connector cable ([get it here](http://www.ebay.com/sch/i.html?_nkw=9v+jack)) ~$2
9. Mini servo motor for the pen-lift mechanism (HD-1160A or similar, [get it here](http://www.ebay.com/sch/i.html?_nkw=HD-1160A)) ~$9
10. Two continuous-rotation servo motors (SM-S4303R or similar, [get them here](http://www.ebay.com/sch/i.html?_nkw=SM-S4303R)) ~$9 each
11. Zip-ties ~$1
12. Dry-wipe marker pen (approx 16-17mm thick) ~$3

The total estimated build cost is $81 per robot (excluding 3D-printer material).

1 - Assemble the main motors
=
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/2_motors_1.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/2_motors_2.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/2_motors_3.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/2_motors_4.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/2_motors_5.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/2_motors_6.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/2_motors_7.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/2_motors_8.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/2_motors_9.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/2_motors_10.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/2_motors_11.jpg)  


2 - Mount the servo for the pen lifter
=
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/3_penServo_1.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/3_penServo_2.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/3_penServo_3.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/3_penServo_4.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/3_penServo_5.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/3_penServo_6.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/3_penServo_7.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/3_penServo_8.jpg)  


3 - Add a zip-tie, it will be the battery holder!
=
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/4_batteryHolder_1.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/4_batteryHolder_2.jpg)  


4 - Screw the control board in place
=
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/5_controlBoard_1.jpg)  
Two big nuts are used as **spacers.** You could use small pieces of tube instead.  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/5_controlBoard_2.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/5_controlBoard_3.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/5_controlBoard_4.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/5_controlBoard_5.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/5_controlBoard_6.jpg)  


5 - Connect the gyroscope module
=
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/6_gyroscope_1.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/6_gyroscope_2.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/6_gyroscope_3.jpg)  
_Technical details: The gyroscope module is powered through the analog pins, they are set-up as digital outputs, one of them to 5V and the other to 0V (GND). It is possible because the module needs very little power. This is done only to save space and simplify assembly._  


6 - Mount the ultrasound distance sensor
=
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/7_ultrasound_1.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/7_ultrasound_2.jpg)  
**Important:** Make sure the colors match what you see in the picture.  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/7_ultrasound_3.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/7_ultrasound_4.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/7_ultrasound_5.jpg)  


7 - Connect everything to the control board
=
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_1.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_3.jpg)  

- 1. Pen-up servo motor
- 2. Right servo motor
- 3. Left servo motor
- 4. Ultrasound GND

![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_5.jpg)  

- 4. Ultrasound GND
- 5. Ultrasound +5V
- 6. Ultrasound TRIGGER
- 7. Ultrasound ECHO

![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_6.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_7.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_8.jpg)  
Tidy-up the cables with some tape. Remember that a tidy robot will be more fun to play with :-)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_9.jpg)  

8 - Assemble the wheels
=
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/9_wheels_1.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/9_wheels_2.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/9_wheels_3.jpg)  
**Important:** Do not tighten the screws too much, if you do, the wheel will be difficult to turn and the robot will not be able to walk properly.  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/9_wheels_4.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/9_wheels_5.jpg)  


9 - Connect the battery
=
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/10_battery_1.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/10_battery_2.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/10_battery_3.jpg)  
**Important:** Do not turn-on the robot yet. We will need to program it first by connecting it to a computer. We will do this in [[How to use a Phogo robot?]].  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/10_battery_4.jpg)  

![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/assembled_noPen.jpg)  

Perfect! Congratulations for building your first Phogo robot!
=
Fun times ahead! Continue to [[How to use a Phogo robot?]]