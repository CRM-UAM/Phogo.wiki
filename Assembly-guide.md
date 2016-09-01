**So you want to build your own Phogo robot? Here is how!**

First you need to get the following parts:
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/1_all_parts_2.jpg)  

1. 3D-printed Phogo robot chassis ([STL](https://raw.githubusercontent.com/CRM-UAM/Phogo/master/3D_design/robot.stl), right-click->save as)
2. 3D-printed pen holder ([STL](https://github.com/CRM-UAM/Phogo/raw/master/3D_design/pen_holder.stl), right-click->save as)
3. 3D-printed pair of wheels ([STL](https://github.com/CRM-UAM/Phogo/raw/master/3D_design/wheel.stl), right-click->save as), and rubber tire (O-ring, [get them here](http://www.ebay.com/sch/i.html?_nkw=o+ring+40mm))
4. Ultrasound distance sensor (HC-SR04, [get it here](http://www.ebay.com/sch/i.html?_nkw=HC-SR04))
5. Gyroscope module (MPU6050, [get it here](http://www.ebay.com/sch/i.html?_nkw=mpu-6050))
6. Controller board "bq ZUM" (Arduino with bluetooth and 3Amp power supply) ([get it here](https://www.pccomponentes.com/bq-zum-core-placa-arduino))
7. Screws, nuts and spacers to hold the controller board
8. Battery and connector cable ([get it here](http://www.ebay.com/sch/i.html?_nkw=9v+jack))
9. Mini servo motor for the pen-lift mechanism ([get it here](http://www.ebay.com/sch/i.html?_nkw=mini+servo))
10. Two continuous-rotation servo motors ([get them here](www.ebay.com/sch/i.html?_nkw=continuous+servo))
11. Zip-ties
12. Dry-wipe marker pen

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
__Technical details: The gyroscope module is powered through the analog pins, they are set-up as digital outputs, one of them to 5V and the other to 0V (GND). It is possible because the module needs very little power. This is done only to save space and simplify assembly.__  


6 - Mount the ultrasound distance sensor
=
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/7_ultrasound_1.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/7_ultrasound_2.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/7_ultrasound_3.jpg)  
**Important:** Make sure the colors match what you see in the picture.  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/7_ultrasound_4.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/7_ultrasound_5.jpg)  


7 - Connect everything to the control board
=
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_1.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_2.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_3.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_4.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_5.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_6.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_7.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_8.jpg)  
Remember that a tidy robot will be more fun to play with :-)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/8_connections_9.jpg)  

8 - Assemble the wheels
=
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/9_wheels_1.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/9_wheels_2.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/9_wheels_3.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/9_wheels_4.jpg)  
**Important:** Do not tighten the screws too much, if you do, the wheel will be difficult to turn and the robot will not be able to walk properly.  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/9_wheels_5.jpg)  


9 - Connect the battery
=
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/10_battery_1.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/10_battery_2.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/10_battery_3.jpg)  
**Important:** Do not turn on the robot yet. We will need to program it first by connecting it to a computer. We will do this in [the next part](How to use a Phogo robot?).  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/10_battery_4.jpg)  


10 - Mount the marker pen
=
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/11_penHolder_1.jpg)  
**Important:** ONLY use a dry-wipe marker, be careful not to stain the table O:-)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/11_penHolder_2.jpg)  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/11_penHolder_3.jpg)  
Make sure the tip does not touch the table when the pen motor is up.  
![](https://github.com/CRM-UAM/Phogo/blob/master/Media_files/tutorial/assembly/11_penHolder_4.jpg)  

Perfect! Congratulations for building your first Phogo robot!
=
Fun times ahead! Continue to [[How to use a Phogo robot?]]