# Basics 
The Elegoo kit is an Arduino starter kit that allows us to create electronic circuits for various creative projects. There are several Elegoo kits available, but the once we're using includes the Arduino UNO R3 microcontroller. Arduino is an open-source hardware and software company, project and user community that designs and manufactures single-board microcontrollers and microcontroller kits for building digital devices. We'll be making use of software provided by Arduino and the Elegoo starter kit for this project. 

### Arduino Board & Other components
The Arduino UNO is a circuit board with input and output connections attached to a micro-controller (which is a little computer and a chip). The components in the box come with descriptions of their functionality. 

You can find other additional components for order at the [SparkFun](https://www.sparkfun.com/ (Links to an external site.)), [Jameco](https://www.jameco.com/ (Links to an external site.)), and [AdaFruit](https://www.adafruit.com/ (Links to an external site.)) sites. 

### Getting Started 
Once you have your starter kit, you'll need to download the [Arduino IDE](https://www.arduino.cc/en/main/software) for your operating system. There is also an option to start coding from the online IDE (it's similar to the P5.js editor used in the previous project). This IDE (Integrated Development Environment) is where you will write your code, and it is the software used to upload your code to the Arduino UNO board. 

Like the P5.js site, Arduino provides a [Language Reference](https://www.arduino.cc/reference/en/) page that details all built-in functions available to use in your code as you create projects. This page is **extremely helpful**, and should be referenced often as you work through examples and get started on your projects. 
#### _the reference page_
describes the functions needed to work with digital and analog input and output (I/O), time, random numbers, strings and characters, USB functions and more 

** **let's walk through the IDE** ** (follow [Getting Started With Arduino UNO ](https://www.arduino.cc/en/Guide/ArduinoUno) tutorial 

## Arduino Project Examples  
* [Arduino Music Instrument](https://youtu.be/YF24gxDccVY)
* [Arduino UNO Fingerprint Door Lock](https://youtu.be/qXSQJBuejyY)
* [Arduino Robot Car](https://howtomechatronics.com/tutorials/arduino/arduino-dc-motor-control-tutorial-l298n-pwm-h-bridge/)
* [Arduino Universal Remote Control ](https://www.hackster.io/ArduinoBasics/grove-ir-universal-remote-project-7ab87f)
* [Laser Tripwire Alarm ](https://www.hackster.io/SurtrTech/laser-tripwire-alarm-arduino-e8922b)

## Video Tutorials 
* [Getting Started in Electronics #1 Elegoo and Arduino Super Starter Kit](https://www.youtube.com/watch?v=A21eaw4V8_4)
* [Learn Arduino from scratch to expert using the Elegoo Uno, Tutorials 1,2 and 3](https://www.youtube.com/watch?v=SJ6MAKyyPKA)

## Resources 
* Arduino provides a [Language Reference](https://www.arduino.cc/reference/en/) page that details all built-in functions available to use in your code as you create projects.
* Here are over 200 mini projects built using Elegoo componentss https://www.hackster.io/elegooofficial/projects
* Visit the Makezine project gallery for tons of inspiration for projects https://makeprojects.com/home?utm_source=makezine_nav
* Instructables posts well explained arduino project examples and ideas  https://www.instructables.com/Arduino-Projects/
* Projects from Hacker IO that aren't Elegoo specific https://www.hackster.io/arduino/projects

***

## Lab 9: The IDE, Libraries, and Manipulating Simple Input (10/28/21) 
We'll start by getting familiar with the Arduino, the Elegoo starter kit components, and introductory tutorials that show us how to program and implement different examples. Elegoo provides a [tutorial booklet](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf) that we will reference (you will also be asked to watch YouTube videos and other tutorials). 

### What's in the Kit? 
The [super starter kit booklet ](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf) details about 36 components inside the kit in the "Packing List" section that starts on page four. 

**For part of this lab, we'll be using**: (1) Elegoo Uno R3, (1) 5mm red LED, (1) x220 ohm resistor, (1) x1k ohm resistor, (1)x 10k ohm resistor, (2)x M-M wires (male to male jumper wires) 

### Lab Lessons  
Lab 9 walks through lessons 0-5 of the [starter kit booklet](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf). [This](https://www.youtube.com/watch?v=SJ6MAKyyPKA) tutorial may be helpful to follow if you need a better visual aid aside from images in the booklet. The starter code for these lessons is not located on Github, we will use the built-in example code from the Arduino IDE (open the software and click File > Examples to see example code) 

**Lesson 0: Installing the IDE** 

Details the process of installing and configuring the Arduino IDE for both Windows and Mac OS X. 

**Lesson 1 on Adding Libraries and Opening Serial Monitor is covered in the next lab (number 10) ** 

**Lesson 2: Blink**

In [this lesson](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf#page=29), you will learn how to program your UNO R3 controller board to blink the Arduino's built-in LED, and how to download programs by basic steps. 

To find the starter code, open the Arduino IDE software then click File > Examples > 01.Basics > Blink , then follow along with the lesson that is linked in the paragraph above this one. You'll need to rename the example file, as Arduino example code is 'read only'.

When you plug the UNO board into your computer, the LED that we're manipulating should already be on, like this:
![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/L9_Lesson2_1.GIF)

We're modifying the example code to make the LED blink faster. Updated code should look like this: (there is also a screenshot in the booklet that we're following along with)
![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/L9_Lesson2_2.png)


**Lesson 3: LED**

In [this lesson](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf#page=40), you will learn how to change the brightness of an LED by using different values of resistors. The list of components needed is listed in the lesson (linked), the components look like this:

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/L9_Lesson3_1.1.png)

**please read the lesson, it provides great detail on LEDs, resistors, breadboards etc.**

There are wiring diagrams and photos in the lesson, but here's an image of what my board looks like: 

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/L9_Lesson3_2.jpg)
![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/L9_Lesson3_3.jpg)

If you remove and re-insert the red wire, you can see how it acts like a switch to turn the LED on and off
![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/L9_Lesson3_4.GIF)

**Lesson 4: RGB LED** 

This [lesson](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf#page=47) starts with an LED in Red color state, then fades to Green, then Blue, and finally, back to Red (cycling through colors) 

A list of materials is included in this section of the booklet, but heres what everything looks like: 

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/L9_Lesson4_1.jpg)

Your code should look like this:

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/L9_Lesson4_2.png)

The final board will include the RGB LED that cycles through varying shades of red, green, and blue. See the wiring diagram on page 55

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/L9_Lesson4_3.GIF)


**Lesson 5 (Technical Exercise): Digital Inputs** 

Try this at home before the next lab session. 
 
The [digital inputs lesson](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf#page=56) uses push buttons with digital inputs to turn an LED on and off. Pressing the button will turn the LED on, and pressing the other buttons will turn it off. A [video tutorial](https://www.youtube.com/watch?v=rbeHQ80dux8) is also accessible. 

Here's what you need: 

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/L9_Lesson5_1.png)

Your code should look like this: 

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/L9_Lesson5_2.png)

***

## Lab 12: Continuing I/O & Household Items  (11/13/20) 
**Recall the Project 3 description on canvas: find an object in your household and build a tangible interaction with it to emphasize what form of expression is possible with it; how can digital media assist to turn the object into a performative one?**

With this in mind, we will still be exploring inputs and outputs but we shift to working on ways to extend a household item with the components of the Elegoo kit. Today's labs will be at the basic level, but students with more Arduino experience are encouraged to experiment with more complex examples found on the web (or to start on project 3). 

As motors are interesting output devices used in many creative projects, we'll be further exploring the differences between the stepper and servo motors to understand when to choose between the two as you think about your own ideas for project #3. We'll also incorporate other input and output devices found in our kits, but you can also experiment with your own combinations. 

### *Background: The Servo Motor VS Stepper Motor*

"Choosing the right motor is critical for the efficiency and productivity of your motion control applications. It can be difficult to choose between servo motors and stepper motors as there are so many considerations: cost, torque, efficiency, speed, circuitry and more. It helps to first understand what differentiates these motors and the particular pros and cons each provides. You can then align the capabilities of the motor with the needs of your application.

The main difference between these motors comes from the overall pole count. Stepper motors have a high pole count, usually between 50 and 100. Servo motors have a low pole count – between 4 and 12. This difference in pole count means that stepper motors move incrementally with a consistent pulse in a closed loop system. Servo motors require an encoder to adjust pulses for position control.

_pros and cons of stepper motors_: Stepper motors, due to their high pole count, offer precision drive control for motion control applications. They have a high torque at low speeds, and they’re also relatively inexpensive and widely available.

Stepper motors have limitations though. At high-speeds, they lose nearly all of their torque, sometimes up to 80%. They produce high vibrations levels and are prone to resonance issues. Stepper motors also produce high amounts of heat, which can be an issue in certain applications.

_pros and cons of servo motors_: The main benefit of servo motors is they provide high levels of torque at high speed – something stepper motors can’t do. They also operate at 80 – 90% efficiency. Servo motors have many advantages, but a major drawback is that they are more expensive than stepper motors" (we shouldn't have to worry about this, unless you'll be purchasing extra motors that aren't part of the Elegoo kit).

-- excerpts from the [Motion Control & Motors Blog](https://www.motioncontrolonline.org/blog-article.cfm/Servo-Motors-vs-Stepper-Motors-in-Motion-Control-How-to-Choose-the-Right-One-for-Your-Application/34) 

For a more in-depth explanation, see this informative blog posted at the [Machine Design site](https://www.machinedesign.com/mechanical-motion-systems/article/21836868/whats-the-difference-between-servo-and-stepper-motors). It discusses additional pros, cons, details about sizes and speeds, implementations, and recommendations. 

### *1 IR Remote Control with Display & Movement*

**Task A:** In [this example ](https://create.arduino.cc/projecthub/razangry1731/ir-servo-with-lcd-display-and-buzzer-allarm-550a6e?ref=tag&ref_id=ir&offset=6), we will be connecting an input with two outputs to control an object attached to a servo motor. We'll learn how to make the servo move with an IR (infared) remote control and then display the degree measurement on an lcd screen. 

You'll need: a buzzer, servo motor, IR remote control, IR receiver, jumper wires, arduino UNO, breadboard, potentiometer, and LCD display

![](https://hackster.imgix.net/uploads/attachments/1195802/_c3n08aQG4F.blob?auto=compress%2Cformat&w=900&h=675&fit=min)

The wiring diagram and starter code can be found [here](https://create.arduino.cc/projecthub/razangry1731/ir-servo-with-lcd-display-and-buzzer-allarm-550a6e?ref=tag&ref_id=ir&offset=6), but see the image below for an idea of the modified setup. 

**Task B:** Let's modify the Task A to use the stepper motor this time. While wiring may look slightly different, [reference this example](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf#page=161) 
to replace the servo motor with the stepper motor. You will need to modify the code to manipulate the stepper motor instead, but be sure to keep the LCD screen and other components functional. There is also another example of using the remote to drive a stepper motor [here](https://www.adeept.com/learn/tutorial-38.html), for a reference other than the Elegoo starter kit booklet (the starter code included). 

![](https://www.adeept.com/upload/learn/image/20190820/1566272912958766.png)

**Task C:** Find or create a lightweight item to attach to your motor in order to control its movement. There are lots of youtube videos that show simple to complex configurations of stepper motors and objects. These videos show projects that connect objects to either of the two motor types using hot glue, string, soldering irons etc., so there are several methods for achieving the attachment. Here are some videos for reference:

* https://www.youtube.com/watch?v=KPelWQ7XBu4 (at 0:56 , you'll see a pencil-looking object connected to a stepper motor, the motor moves based on sound input) 

* https://www.youtube.com/watch?v=KPelWQ7XBu4 (at 4:25 , several servo motors are attached to a fan and bubble wand. you'll need to purchase additional motors to imitate a more complex example like this)

* https://www.youtube.com/watch?v=kA_pbMR6jVs this example shows popsicle sticks attached to several servos, which are controlled by a joystick (see last week's lab for the joystick example. you can attach the joystick to a variety of household items if you choose to use it for your project) here https://urbanarmor.org/news/ is a similar example with popsicle sticks that could be considered a performative extension

* https://www.youtube.com/watch?v=9yrP1CZN3Ds this example uses one servo motor and the ultrasonic sensor to create a smart dustbin. it's a good example of how to connect strings to the servo. 

[Other examples](https://create.arduino.cc/projecthub/doug-domke/servo-motor-artwork-79e2d3) make use of many motors, with home made paper strips attached to each motor to simulate "servo motor artwork" as seen below 

![](https://hackster.imgix.net/uploads/attachments/985796/blob_Bx79isDDur.blob?auto=compress%2Cformat&w=900&h=675&fit=min) 

***

## Lab 11: I/O & Household Items | Basic + Advanced (11/06/20) 

** Lesson 1: libraries and serial ** 
Once you are comfortable with the Arduino software and using the built-in functions, you may want to extend the ability of your Arduino with additional libraries. See the booklet on [installing a library](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf#page=20), then skip to the **Arduino Serial Monitor** section pg 25. 

**NOTE** If you're using Mac OS X when opening the serial monitor, you'll need to click Tools > Port > then select the port you want to use. Then, click Tools > Serial Monitor to open the serial monitor window. It should look like this 
![Serial Monitor Snapshot](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/L9_Lesson1.png)
**Recall the Project 3 description on canvas: find an object in your household and build a tangible interaction with it to emphasize what form of expression is possible with it; how can digital media assist to turn the object into a performative one?**

With this in mind, we will still be exploring inputs and outputs but we shift to working on ways to extend a household item with the components of the Elegoo kit. Today's labs will be at the basic level, but students with more Arduino experience are encouraged to experiment with more complex examples found on the web (or to start on project 3). 

The following examples extend some common things that we all are likely to have laying around somewhere in our homes. 

### *1 Social Distancing Buddy (tasks A & B) basic*
[Hackster IO](https://www.hackster.io/vishurnc/social-distancing-buddy-b31b2b) has put together an example that uses some of the basic elements from the Elegoo complete starter kit. It extends a piece of cardboard (you can also experiment with cutting the necessary holes into a stack of paper) to make a social distancing buddy. Click this link to follow along with the example to create your Buddy. 

Task A: You'll need: Arduino UNO board, ultrasonic sensor, buzzer, jumper wires, 9V battery to assemble the social distancing buddy 

![](https://hackster.imgix.net/uploads/attachments/1209192/_XOowoBYuUg.blob?auto=compress%2Cformat&w=900&h=675&fit=min)

Task B: Connect the LCD module to display the distance that a person is from the social distancing buddy. Here's an [example of the LCD display](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf#page=99) in action that you can reference to connect it. You may need to grab your bread board for this task. 

Your LCD module should be integrated with the rest of the components in your social distancing buddy

### **2 Joystick-controlled Objects (advanced)** 

In this example from [Instructables](https://www.instructables.com/Fun-Projects-With-Elegoo-Uno-R3-Super-Start-Kit-Jo/), you'll be trying to control the direction and speed of a DC motor by a joystick with the help of Arduino. You'll make this integrated by attaching the joystick to a household item of your choosing (the base that connects to the joystick can be screwed into surfaces). 

All of the elements you need can be found in your Elegoo complete starter kits, and are shown below (Arduino Uno, L293D, DC Motor, Joystick Module, Breadboard with DC Power supply, Jumper Wires) 

![](https://content.instructables.com/ORIG/FKJ/EAJ6/JL47H50J/FKJEAJ6JL47H50J.jpg?auto=webp&frame=1&width=933&height=1024&fit=bounds&md=6bacc4bc2fabc2a9c175bd561b222108)

![](https://hackster.imgix.net/uploads/attachments/556192/FUW1Y0LJL47H50K.jpg?auto=compress%2Cformat&w=900&h=675&fit=min)

Once everything is working, think of an object to connect your joystick to and consider the user experience of making this object performative 

### **3 Light sensing, cellphones + other objects** 
The photocell is an analog input that senses light, where light values can be used to make decisions and trigger other components in our circuits. Since this is our first look at the photocell, see [this basic example](https://www.hackster.io/NechaevXG7/photocell-controlled-led-bf3e36) circuit to get an idea for how it works (be sure to look at the code as well). 

Once you know how the photocell works, choose an object for the photocell to control (i.e. servo motor connected to a household object). Connect your chosen object to the breadboard (reference the wiring diagram for whatever example you choose) and tweak the photocell code to trigger your object depending on light levels. 

The flashlight from your cellphone (you could also use an actual flashlight) can be made part of the performative experience of this example. It is an item that most of us have that can be used to trigger the photocell, which will trigger another element. 

***

## Lab 10: Inputs, Outputs, & Connectivity | Basic + Advanced (10/30/20) 
The first two labs will be spent getting to know the Arduino, the Elegoo starter kit components, and on introductory tutorials that show us how to program and implement different examples. This projects requires the use of at least one "input", one "output", and the inclusion of connectivity (i.e. sending data from the Arduino board to our program). 

We'll start by understanding how specific I/O components work on their own, and then we'll do an integrated example at the end, which combines multiple components to make a complete mini project. 

### Lab Part A - Basic I/O
  
Lab 10 makes use of some of the lessons from the [starter kit booklet](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf). [This](https://www.youtube.com/watch?v=SJ6MAKyyPKA) tutorial may be helpful to follow if you need a better visual aid aside from images in the booklet. We will also follow other projects from the web. 

**1) Basic Servo Motor Output**    

[This lesson](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf#page=73) walks through the basics of using and connecting the servo motor. The exercise sends electric pulses to the UNO board, which then tells the servo which direction to move. **grab the sample code under Arduino > Lab 10 > servo**

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/Lab10_s1.jpg)

Grab 1x UNO board, 1x servo motor, 3x male-to-male wires and follow along with the linked example  

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/Lab10_s2.jpg)

You can choose from 1 of 3 blades to attach to the servo motor 

Here's what it'll look like 

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/Lab10_s3.GIF)

**2) Potentiometer Input** 

Since we'll be using the potentiometer in another part of today's lab, you'll work through [this lesson](https://www.instructables.com/Arduino-Potentiometer-Analog-Input-Tinkercad/) from Autodesk's Tinkercad website. You may want to follow this [youtube video](https://www.youtube.com/watch?v=-EDYMQ9lczA) if you're prefer more visual aid. **grab the sample code under Arduino > Lab 10 > potentiometer**

Here's what you'll need: 

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/Lab10_p1.jpg) 

After everything is connected, your board will look something like this:

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/Lab10_p2.jpg)

**3) Using the Potentiometer, Servo Motor, and LED together**

Now we'll combine the previous exercises to create a circuit that uses the potentiometer to control the LED brightness. When the LED reaches a certain brightness, the servo motor will move. **grab the sample code under Arduino > Lab 10 > servo_and_potentiometer**

Connect both components and upload the servo_and_potentiometer code to the board. Here's an example 

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/Lab10_ps1.GIF)

### Lab Part B - Advanced I/O
For Part B of the lab, we'll be playing with a different set of inputs and outputs. For the input we'll use the ulrasonic sensor, and the output will be the movement of the stepper motor. 

**1) Ultrasonic Sensor** 

Let's use [this example](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf#page=77) to complete this very simple circuit for the ultrasonic sensor, which will be used at the end of Part B. Grab the ultrasonic sensor and four female-to-male wires. 

Here's what you'll need: 

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/Lab10_u1.jpg)


**2) Stepper Motor** 

This exercise walks through one way of driving the stepper motor. Refer to the Elegoo [exercise here](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf#page=153) to complete this part of the lab.

Here's what you'll need:   

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/Lab10_sm1.jpg)

**3) Combining I/O & Serial Monitor Debugging** 

The task here is to combine the steps that you took to assemble the ultrasonic sensor and the stepper motor, and put assemble then on the same board so that they both work together. You will need to combine the code for the sensor and for the stepper in order to upload code that operates both components to the UNO board. 

Here's what the ultrasonic sensor and stepper motor look like all hooked up. **this wiring differs lightly from the wiring in the Elegoo handbook example. use the code from Arduino > Lab 10 > ultrasonic_and_steppermotor and follow along with images**

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/Lab10_usm1.png)

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/Lab10_usm2.png)

![](https://github.com/tblunt18/LMC-6310-/blob/master/Arduino/Images/Lab10_usm3.png)

**4) Give It A Try (extra practice)**
Once you're finished with Parts A and B of the lab, try your hand at completing [lessons 16](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf#page=109) & [17](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf#page=116) from the Elegoo workbook. These two lessons are good practice for learning how to power multiple components on the board through the 74HC595 device, and using multiple resistors. [Lesson 17](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf#page=116) builds on [Lesson 16](http://www.myqueenstown.org/pdf/Elegoo%20Super%20Starter%20Kit%20for%20UNO%20V1.0.2017.7.9.pdf#page=109), with the inclusion of a helpful tutorial on using the serial monitor to control the LED from your computer. 

***


