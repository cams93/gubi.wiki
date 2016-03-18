# Tecnologico de Monterrey
###Campus Guadalajara

# **Gubi**

### <p>Written by:</p>

<p>Itzel Cordero Sánchez, A01113122</p>

<p>Manlio García Rivas, A01224542</p>

<p>Carlos Alberto Vega Rubio, A01114031</p>

<p>Lázaro Cárdenas Guerrero, A01224706</p>

<p>José Carlos Peñuelas Armenta, A01113339</p>

<p>Frida Alejandra Díaz Medina, A01113427</p>

<p>César Augusto García P, A01153737</p>

<p>Sebastián de la Hoz L, A01224439</p>

<p>Christian Miranda E, A01223255</p>

<p>Hector Hurtado F, A01228533</p>

<p>Fernando Chávez R, A00398155</p>

<p>Carlos Augusto Mendoza S, A01225953</p>


**Problem**
<p>The problem that we are trying to fix is that when you arrive to a parking lot, you won’t waste your time trying to find a spot, so what we are doing is fixing it by the implementation of a web page and an app that help us to know if there is an available spot and how to find it.  </p>

**Solution**
<p> The solution that we found to the problem is that when you enter a parking lot, the user that owns the app will be able to know, as soon as they enter the parking lot, which spots are available and in which zones. Because the parkings will be divided in different zones, so you will be able to know the free spots in the zone of your preference. 
The division of the parking lot will be by zones that will be delimited by speed bumps. At the entrance of each zone you will be able to see a screen in which the name of the zone and the number of free spots are display in it. 
The user will be able to see the free spots on each zone, with the help of the app and the app will assign to you the nearest spot of the zone you prefer. The number of cars by zone will be determined by two sensors that will be positioned on the speed bumps that delimited each zone. This sensors will be referred as Sensor 1 and Sensor 2. The Sensor 1 will be located in the exterior part of the zone and the Sensor 2 will be in the inside. With this, if the Sensor 1 is activated and then the Sensor 2, we will know and the app will register that the car is getting inside a zone, on the other hand if the process is inverse, we will know that the car is leaving the zone. There will be screens that will update the amount of cars that are in the zone in real time with the help of the data base and the app. Now that we already have the counter, basically what it does is register when a car enters or leaves a zone, and if it enters it will add a number in the counter, and if it leaves the zone it will subtract a number. </p>

**Database**
<p> For our database we are using Firebase, which is a service that is capable of providing us a backend in the cloud with a source of data in real time. Also, it provides you libraries that can be accessed from IOS and Android apps. 
Firebase is a clear example of the possibilities of developing in the cloud. It allows you to make changes and updates in real time through several devices. This is what connects everything in our software; it connects the card, the app, and the web page.  Now we are going to explain how our firebase is composed and how is divided.
First of all we divided everything in different parking lots, in our case, ITESM and INTEL. Then each parking lot is divided in different zones, in the case of ITESM we have: zone 1, zone 2, zone 3… zone 10, we have 10 zones in ITESM and each zone is divided in: Busy, CPool, total, WChair, they will display their numbers. In the case of INTEL we have just 1 zone, and this zone just like in the zones in ITESM we have: Busy, CPool, total and WChair.</p>

**Name**

“Gubi” is the name that we chose, because it sounds gently and it’s easy to remember.
The color orange is to show the sensation of innovation, modernity and youth, and the color grey is to give a little touch of elegance without doing it monotone. 

**Slogan**

The slogan of Gubi is to challenge the user to reflex about the complexity that involves parking in any place. 

**Icon**

The icon of the application is the first letter of the name Gubi, it’s written with the principal colors of the app, orange and dark grey. 

**Pet**

The pet of Gubi is a shiba. The shiba is a really loyal dog and skilfull that its able to do several task without any stress. Also the shiba is really good at multitasking. 

**App**

The app we have been developing has buttons that gave us the chance of choose in which place we want to park this places are added in the database and when the database is edited the app will be edited automatically too, then when we click in the button of the place of our preference, it goes to the next screen and it give us the option to select which zone is the best one for us, then the app will display a little map that will show the free spots that you could choose. Our app was developed in Android Studio.

**Web**

The webpage has access to the database displaying a map with the parking zones highlighted. When someone hovers the mouse over the zone a tooltip is displayed with the name, number of cars inside the zone and number of spots available. You can also access a graph that shows the same information for each zone at the same moment and if you wish you can access the information 

**Tools**
 * Intel Edison: The card that we are using is the Intel Edison it is designed for expert makers, entrepreneurs, and some industrial IoT applications, the Intel® Edison compute module provides ease-of-development for a range of prototyping projects or commercial ventures when performance matters.
  * Intel® Atom™ system-on-a-chip (SoC) based on leading-edge 22 nm Silvermont microarchitecture including a dual-core CPU and single core microcontroller (MCU)
  * Integrated Wi-Fi, Bluetooth LE, memory, and storage
  * Support for more than 30 industry-standard I/O interfaces via a 70-pin connector
  * Support for Yocto Linux, Arduino, Python, Node.js, and Wolfram
  * Open source community software tools enabling ease of adoption and inspiring third-party app developers to build apps for consumers.
  * EDI1.SPON.AL.S (System-On-Modules - SOM Edison Module IoT Internal Antenna)

<p>We are also using Grove Starter Kit Plus Intel IoT edition:</p>

* Sensors: We used 2 touch sensors from this kit. This is a simple touch sensor module. You can use it to replace a traditional push button. Using the TTP223-B touch detector IC It measures the capacitance of a metallic pad. It can detect the change in capacitance when a finger is near it.
 * Grove compatible interface 
 * 2.0-5.5V DC supply 
 * response time max about 60mS at fast mode, 220mS at low power mode @VDD=3V 
 * Low power consumption 
 * 2.0cm x 2.0cm twig module 
 * Power indicator led 

* Buttons: We use 2 buttons from this kit. This new version of button twig contains one independent button, which are configured with pull-down resistor.

* We use an LCD RGB backlight. This Grove enables you to set the color to whatever you like. It takes I2C as communication method with your microcontroller. So number of pins required for data exchange and backlight control shrinks from 10 to 2.

 * Input Voltage: 5V
 * Operating Current:
 * CGROM: 10880 bit
 * CGRAM: 64*8 bit
 * Colorful RGB Backlight
 * Built-in English and Japanese fonts
 * I2C communication, uses only two IOs
 * Automatic power-on reset

