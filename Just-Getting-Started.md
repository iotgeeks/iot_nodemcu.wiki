### **Getting Started with NodeMCU**
-Sambhav

Before we start,Lets understand what NodeMCU is and why do we use it for.

Development boards, such as Arduino and Raspberry Pi, are common choices when prototyping new IoT devices. Those development boards are essentially mini-computers that can connect to and be programmed by a standard PC or Mac. After it has been programmed, the development boards can then connect to and control sensors in the field.

Because the "I" in IoT stands for internet, the development boards need a way to connect to the internet. In the field, the best way to connect to the internet is by using wireless networks. However, Arduino and Raspberry Pi do not have built-in support for wireless networks. Developers will have to add a wifi or cellular module to the board and write code to access the wireless module.

So lets get started! 

This Wiki will help you getting started with NodeMCU

### Table of Contents

1.NodeMCU

2.Installing Arduino IDE and Drivers.

3.Assembling the Hardware 

4.Test Code


## NodeMCU 
The [NodeMCU ](http://nodemcu.com/index_en.html) (Node MicroController Unit) is an open source software and hardware development environment that is built around a very inexpensive System-on-a-Chip (SoC) called the ESP8266. The ESP8266, designed and manufactured by Espressif Systems, contains all crucial elements of the modern computer: CPU, RAM, networking (wifi), and even a modern operating system and SDK,but it is quite difficult to work with ESP8266. 

Borrowing a page from playbooks of Arduino and Raspberry Pi, the NodeMCU aims to simplify the development of ESP8266 by making it Plug and Play.

![](https://statics3.seeedstudio.com/seeed/img/2017-03/QluwTVU7FQIvaC8dZy6x2JaM.jpg)


![](https://4.bp.blogspot.com/-CsD9T4NUeMw/VrjblpNQzZI/AAAAAAAAAQs/yMUWFV1qsk4/s1600/NodeMCU_Pinout.png)


##Installing Arduino IDE and Drivers
Lets get started with the software.

First Arduino IDE (Integrated Development Environment) is required to download.Arduino IDE is the text editor to program,compile and upload the code to NodeMCU.

1.Download the software from this link [here](https://www.arduino.cc/en/Main/Software) and install the software based on your System requirements.

2.After the Arduino IDE has been installed,its time to install NodeMCU board in Arduino IDE.
    Go to ``File->Preferences`` and addd the following code in the ``Additional Board Managers URL's``
  ``http://arduino.esp8266.com/versions/2.3.0/package_esp8266com_index.json``

![](https://github.com/iotgeeks/nodemcu/blob/master/Tutorial_Github_sam/preference.PNG)

3.After completing the above steps,go to ``Tools`` and ``Boards`` and then select the ``Board Manager``
![](https://github.com/iotgeeks/nodemcu/blob/master/Tutorial_Github_sam/board%20manager.png)

4.Navigate to esp8266 (Scroll Down) by esp8266 community and click Install. 
![](https://github.com/iotgeeks/nodemcu/blob/master/Tutorial_Github_sam/board%20manager%20open.PNG)

5.After installing the Boards, you can again go to  ``Tools`` -> ``Boards`` and check the ESP8266 Modules,but where are the ports?? We need to install Drivers so that NodeMCU can talk with us!

![](https://github.com/iotgeeks/nodemcu/blob/master/Tutorial_Github_sam/esp_Boards.gif)<br>
### Installing Drivers
There are two manufacturers of NodeMCU
1.Amica<br>
![NodeMCU amica](https://github.com/iotgeeks/nodemcu/blob/master/Tutorial_Github_sam/amica.jpg)<br>
2.Lolin <br>
![NodeMCU lolin](https://github.com/iotgeeks/nodemcu/blob/master/Tutorial_Github_sam/lolin.jpg)
They both have different drivers,hence different drivers softwares needs to be installed.Don't worry I got that covered too!

The respective drivers are uploaded here-[Drivers](https://github.com/iotgeeks/nodemcu/tree/master/Drivers).
Before that connect your NodeMCU to the System.

**CH340 DRIVER INSTALLATION**(The one for Fat NodeMCU)


1.Extract the ZIP file.
![](https://github.com/iotgeeks/nodemcu/blob/master/Tutorial_Github_sam/cp2102_extract.PNG)
2.Run the SETUP file.


**CP2102 DRIVER INSTALLATION**(Breadboard Friendly One)

1.Extract the ZIP file

![](https://github.com/iotgeeks/nodemcu/blob/master/Tutorial_Github_sam/cp2102_zip.PNG)

2.Run the ``CP210xVCPInstaller_x64.exe`` -for 64 bit System, ``CP210xVCPInstaller_x86.exe`` -32 bit System

![](https://github.com/iotgeeks/nodemcu/blob/master/Tutorial_Github_sam/cp2102_extract.PNG)


## Assembling the Hardware 
**Finally to the fun part**<br>
1.Connect the board if not connected to the computer.<br>
2.Go to ``Tools->Boards->NodeMCU 1.0 (ESP 12E Module)`` <br>
3.Go to ``Tools->port`` and select the port which corresponds to NodeMCU Module(It generally changes from system to system)

You are ready to go to coding part!

##Test Code
1.Best way to check if NodeMCU is functioning properly, is to run a test code.
2.Go to ``Files->Examples->01.Basics->Blink``<br>

![](https://github.com/iotgeeks/nodemcu/blob/master/Tutorial_Github_sam/test_code.PNG)

3.Upload the code by clicking on the right arrow button or ``Ctrl+U``. The uploading might take upto 1 minute max.
The LED built-in the NodeMCU will start to blink after the program has been uploaded.

![](https://github.com/iotgeeks/nodemcu/blob/master/Tutorial_Github_sam/nodemcu_blink.gif)



