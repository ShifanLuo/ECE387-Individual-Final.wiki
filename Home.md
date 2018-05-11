### Background
Nowadays, radar has been used in our daily life. For example, our cars have radar to detect object and help us avoid car accidents. Military uses radar to guiding missiles. A radar system consists of a transmitter producing electromagnetic waves in the radar microwaves domain, a transmitting antenna, a receiving antenna (often the same antenna is used for transmitting and receiving) and a receiver and processor to determine properties of the object. Radio waves (pulsed or continuous) from the transmitter reflect off the object and return to the receiver, giving information about the object's location and speed. 

### Description
In this project, I used an Arudino Uno as the micro-controller. I used ultrasonic sensor as the detecting part, because ultrasonic sensor works just like radar, it sends the ultrasonic wave and receive the reflected ultrasonic wave. To make the ultrasonic sensor can scan, the ultrasonic sensor will mounted on the servo motor. Also I made it visualized by using Processing. The ultrasonic sensor collect the distance data, and the servo motor collect the degree data. All the data will send to Processing through Arudino Serial port. All the data will transfer to a visualized radar graph by using Processing. 

### Parts
Arduino Uno

Ultrasonic Sensor

Wires

Servo Motor

### Overview
[[https://github.com/ShifanLuo/ECE387-Individual-Final/blob/master/Radar.jpg]]
### Radar Graph
[[https://github.com/ShifanLuo/ECE387-Individual-Final/blob/master/RadarGraph.PNG]]

### Demo Video
[[https://youtu.be/LpIVHP-HHg8]]