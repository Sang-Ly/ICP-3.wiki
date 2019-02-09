Wiki ICP 3

### Introduction
Creating an in class project of a weather station using sensors to view a variety of climate changes. Such as, the temperature, atmospheric pressure, humidity, dust, light and ultra violet ray. With the provided sensor we are able to read and transmit data at real time. 

### Objectives
The objective of this in class project is to make each component work along side each other. When the temperature sensor is running the atmospheric pressure, humidity, dust, light and ultra violet ray sensor has to run along side with the temperature sensor. Because the sensor are running simultaneously we are able to view data from the sensor at real time.

### Approach/Method
The approach and/or method we used to complete this task was to create each sensor individually and testing each component for clearness and accurate before moving onto the next sensor. With the temperature sensor we put together the hardware and made sure it has power, LCD work properly and able to connect to Arduino. After the hardware component are assemble we moved onto the software portion to make the temperature reading accurate. After finishing and displaying the temperature on our LCD we transmit our data onto thingspeak for a real-time view. We then continue with the next component hardware; building barometer module, light sensor module, and Dust sensor module. For each sensor we create the software and upload the data onto thingspeak for real-time visualization. 

### Workflow
The workflow for in class project 3. We made sure one component of the task is fully complete before we move onto the next component of the task. We first started with putting the hardware of the temperature together by connecting the Arduino to a power sources than connecting the temperature sensor to the power sources along the Arduino connection. From there we began to code to activate the sensor. Once the sensor is active we transmit the data coming from the temperature sensor to thingspeak for real-time view. We repeated the process for all the sensor; barometer, light and dust to measure atmospheric pressure, dust, and light.

### Circuit Diagram
<a href="http://tinypic.com?ref=2q1x83b" target="_blank"><img src="http://i65.tinypic.com/2q1x83b.jpg" border="0" alt="Image and video hosting by TinyPic"></a>
This circuit diagram is how we connect our hardware component for our temperature sensor to measure the temperature and humidity. We connected the temperature sensor onto the power sources and connected the Arduino to the power sources as well. 

<a href="http://tinypic.com?ref=68vhc4" target="_blank"><img src="http://i68.tinypic.com/68vhc4.png" border="0" alt="Image and video hosting by TinyPic"></a>
This circuit diagram is how we connect our hardware component for our barometer sensor to measure atmospheric pressure. We first connected the barometer to the power sources and Arduino.

<a href="http://tinypic.com?ref=vyt6w4" target="_blank"><img src="http://i65.tinypic.com/vyt6w4.jpg" border="0" alt="Image and video hosting by TinyPic"></a>
This circuit diagram is how we connect our hardware component for our Dust sensor to measure surrounding dust particle. We first connected our sensor to a power sources and to the Arduino.

We connected the same thing for the light sensor however no diagram for the light sensor.

### Parameter
In our in class project coding we had to include the parameter thingspeak to allow us to transmit data from our sensor to thingspeak cloud, so we could have real time visualization of the data. We also included internet wifi parameter in our program to allow the connection of our data to be transmitted to thingspeak cloud services. The other parameter we had to include were the temperature, barometer, light and dust sensor to access the sensor.