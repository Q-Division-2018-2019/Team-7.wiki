# Need statement 
**Making a machine which can _SORT different objects_ based on the **object color**, **size or shape**.**

# Pertinent information 
## Introduction
Machines are known to be more efficient and accurate than human beings as considered in large scale.Work fatigue on assembly lines can result in reduced performance and brings many challenges in maintaining the quality of the product. Automating many of these tasks may reduce the risk and increases the efficiency of the product. The purpose of the machine is to design and implement which automatically separates products based on their color, shape or size.

To reduce human efforts many types of sorting machines are designed in domestic and industrial scale. A common requirement in the field color and size sorting is that color sensing and identification.

## Benefits
Affordable.
Easy to use.
Speed reliability.
Differentiating products easily.
Flexibility.
Accuracy. 

Sources of information.

[1.]
((https://youtu.be/g3i51hdfLaw))

The basic machine or project made in this video shows how the marbles or skillets are sorted based on the color using various mechanical and electronic components.

[2.]
(https://youtu.be/4DbrWAGDADs)

The usage of color sensor in a brief manner is explained in this type of sorting machine which is a DIY type of color sorting machine.

[3.]
(https://youtu.be/w8j7vk2K2L0)

In this video a conveyor type of belt is used and a robotic arm is made to push the sorted objects to their boxes respectively and the mechanism involved is different than the above two video which uses servo motors.

[4.]
(https://youtu.be/enWL7-eRvqM)

This machine sorts on the bases of size and diameter having a different mechanism involved in usage of stepper motor and LDR or laser pass detector and making use of aluminum as the mechanical component.

[5.]
(https://youtu.be/WegkvEuTkIY)

Here the machine is sorting some boxes based upon their area and using a ultrasonic sound sensor to detect the height of the box and conveyor belt is made to use to transfer box to their respective area.

[6.]
(https://youtu.be/RP_ADPMHKFs)

This is a basic coin sorting machine and counts the coins and counts total sum in currency using a infrared and reflective sensor, and the machine uses a digital display system making the machine more electronic.

[7.]
(https://youtu.be/DJilHknCstA)

This machine is used to sort two types of bottles based on their heights and detect defected bottles.
Defected bottles sort by using Image Processing Techniques in MATLAB and real time communicating with the STM32F4 board.  
Bottle heights are detect by lasers. Non defective short bottles move to the left side of the conveyor.Non defective tall bottles move to the right side of the conveyor.Non defective tall bottles move to the right side of the conveyor.

[8.]
(https://youtu.be/0lSDWpmyxa8)

This is a another type of sorting machine which uses a moisture sensor and IR sensor to differentiate dry waste and moist waste, which can be used in large scale like in industries and factories.

# Existing solution:
The existing solutions of the problem are:

[Figure 1 color sorting machine]
![](http://en.hfjiexun.com/index.php?ac=public&at=zoom&filename=upfile%2Fen%2F2016%2F11%2F25%2F20161125111758_855.jpg&w=340&h=340&iszoom=1)

## Photoelectric based sorter:

[Figure 1.1]
![](http://www.chinacolorsort.com/upload/2017-11/2017111052559417.jpg)

Its basically a color sorter used in large scale industries to sort the grains and fruits based on their colors,it uses various types of electronic and mechanical components.The design of this type of machine is done through metal or aluminum and power supplied to it is mainly AC source.In large scale industries this machines mainly works on the principle of photoelectric detection technology and separates items by their colors and size.

## DIY based color sorter

![](https://cdn.eeweb.com/projects/featured-projects/Arduino-Color-Sorter-Project.jpg)

This type of sorting machine is used in domestic purposes and used to differentiate small skillets and marbles. It uses a simple color sensor TCS3200 and uses simple servo motors to run on a battery or any DC source.It is fully automatic and mostly compact in size with small dimensions of length, breadth and height.The mechanical parts used in this project are some wood,nuts and bolts.

## Sorting machine based on size:

[Figure 2 : sorting machine based on size]
![](https://media4.picsearch.com/is?ES0qeHc9xtzkxsCnm86WuEt_MCHGM1RTDHswRSzOpDc&height=255)

This machine sorts on the bases of diameter and size of the circular or spherical vegetables. The process in the machine is completely done with the mechanical parts, only the power supply is based on electronics.The machine is used mainly in large scale due to it's larger in size.

## Robot arm controlled machine:

[Figure 3: Robot arm sorter]
![](http://www.rroij.com/articles-images/IJAREEIE-1750-g004.gif)

[Video based on it]
(https://youtu.be/kesjvdQB3ww)

The robotic arm is controlled using servo motors whose degree of rotation is controlled by the on timer of the pulse rail appearing at its control input. According to the structure by the robotic arm various degree of rotation for the servo motor are assigned to carry out the operations.
The arm of the robot is realized using aluminium brackets. Four types of brackets are designed for this propose. Two types of the brackets are for holding the servo motors and two types for the extensions and interconnections of the robotic arm.
he colour sensor identifies the colour of the ball and it sends the data to a microcontroller which controls the arm motion according to the colour of the ball. The motion of the servo motors are controlled in a manner so that each ball is dropped into a respective boxes place in a predetermined position.
The time taken by the robotic arm for a single motion is set to approximately 0.5 seconds. Eight steps of motion of robotic arm are required for a ball to be picked up and to be dropped in the correct basket.That includes motion of arm from the default position, picking a ball, motion to the correct basket, dropping the ball to the basket and return to the default position. The number of steps taken by the arm to pick the ball and drop the ball counts to seven steps and from there to back to default position needed one step. Approximate time needed for the microcontroller to identify colour of the ball is around one second. Therefore the total time needed for picking and dropping the ball including identifying the colour is around five seconds.
Four motors are used in the robotic arm. One to control the rotational motion of the base, one to control the angle at the elbow, one to control the wrist movement and last one to control the gripper, that is to hold and drop the ball. The figure 3 shows the initial position of the robotic arm when power is applied and the robot is ready for operation.

## Components,subcomponents needed for design

1.  DC motor
2.  360 rotation servo motors
3.  Battery or AC source 
4.  Chassis
5.  Arduino nano or mega or uno
6.  Stepper motors 
7.  Color sensors 
8.  LDR sensor
9.  Weight sensor
10. LED or laser
11. Touch sensor
12. Jumper wires
13. Other mechanical components.

## Working Principle

### DC motor: 

[DC motor principle]

(https://youtu.be/LAtPHANEfQo)

A motor is a electrical machine which coverts electrical energy into mechanical energy.The principle of working of DC motor is based on "whenever a current carrying conductor is placed in a magnetic field it experiences the mechanical force".Various types of DC motor are available based on their sizes and RPM of the motors.

### Ardunio:

[Arduino working principle video]

(https://youtu.be/CqrQmQqpHXc)

The ardunio board has a digital input/output pins in which having some are used as PWM outputs, and it has ceramic resonator , an ICSP header, a USB connection,a power jack, a reset button. This contains all the required supports needed for a microcontroller.

### Servo motors:
Are basically like a normal motor but having a capacity to stop at a particular position and return to its original position, they are classified based on their rotations like 180 or 360 rotations servo motors.It can rotate with high precision.if it is used on AC source it is known as AC servo motor and when used on DC it is known as DC serf motor. From this we can get very high to
***
e even if it is very small in size and light weight and it has many applications through all this.

### Stepper motors:   
This are also basically simple motors but this type of motors are capable of rotating at different speeds with high precision, having gears in it makes the motor more accurate and efficient.The torque generated is also high having precise rotation. 

### Color sensor:

[Color sensor video]

(https://youtu.be/CPUXxuyd9xw)

This is a type of sensor having a ability to detect the color i
***
 the surface, usually in RGB scale.Color is the result of interaction between a light source , an object and observer, most industrial color sensors contain white light emitter and three separate receivers.

### Battery:
A battery is a dev  which consists of various voltaic cells.It consists of two half cells connected in series by a conductive electrolyte holding anions and cations. one half cell includes electrolyte and electrode to which anions move or the negative electrode, and the other other half cell includes electrolyte in which cations move or the positive electrode.
 
|SI.No.|Electronic parts/Mechanical parts|Mechanisms/working principle|
|------|--------------------------------|----------------------------|
|1 | Arduino nano or uno or mega (Electronic) | A component with some pins capable of giving a mechanical or electrical output with a input as a code and giving a DC power supply to it|  
|2 | Motors (Mechanical)|The device which converts electrical energy into mechanical energy |
|3| Servo motor (mechanical)| A servo motor is an electrical device which can rotate its shaft at a accurate angle with a great precise|
|4| Circuit board (Electronic)|The working principle of the circui,  board is the base plate insulating material is separated from the conductive copper foil surface layer.| 
|5|Color sensors(Electronic) |Ability to detect a color on the surface usually in the RGB scale| 
|6|IR-sensor (Electronic)|An infrared sensor is an electronic device, that emits in order to sense some aspects of the surroundings.|

## Other industry level sorting machines available:

[Figure 4 : large scale sorting machines]
![industry level](http://www.wysorter.com/export/sites/default/en/.galleries/template-11/products/Agriculture-Color-Sorter/Belt-Type-color-sorter/Belt-type-color-sorter1.jpg)

This a industry level sorting machine capable of sorting in color, size and also in shape.
drawback of this machine is the cost of the machine is to high and it is hardly portable. hence it is rarely used but it is the most efficient one.

## Expected cost on existing solution:

|SI.No.|Materials/items|Total cost (in RS)|
|------|---------------|----------|
|1.|All sensors|500/-|
|2.|Ardunio|1000/-|
|3.|Motors all type|1000/-|
|4.|Mechanical parts and items|1000/-|
| |**Grand total**|3500/-|

 ## References:

1. ((https://youtu.be/g3i51hdfLaw))

2. (https://youtu.be/4DbrWAGDADs)

3. (https://youtu.be/w8j7vk2K2L0)

4. (https://youtu.be/enWL7-eRvqM)

5. (https://youtu.be/WegkvEuTkIY)

6. (https://youtu.be/RP_ADPMHKFs)

7. (https://youtu.be/DJilHknCstA)

8. (https://youtu.be/0lSDWpmyxa8)

9. (https://youtu.be/LAtPHANEfQo)

