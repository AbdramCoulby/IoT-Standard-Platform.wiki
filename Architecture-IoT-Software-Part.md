# Software Part of IoT Architecture

In this section we will present in more detail all necessary software for the proper functioning of our IoT platform.

We'll use : 
*  *Arduino IDE software for programming Arduino boards*
*  *ThingSpeak platform to collect our sensor data on the cloud and develop IoT apps*
*  *The Apache server will be used to establish communications with the HTTP protocol*
*  *You can also view the results obtained from mobile 
applications such as Blynk or ThingView*

## Arduino IDE 

This is the programming environment that will allow us to write the codes that we will upload to Arduino boards.

In the void setup () section, the operations are executed only once, but in the void loop () section the operations are repeated in niment, as long as the object is connected to a power source.

In the Tools tab then type of card, we choose the Arduino UNO or the Arduino MKR1000 as needed.

![*Arduino IDE*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Architecture/Images/ide.png "Arduino IDE")

## ThingSpeak Platform

ThingSpeak is an open-source Internet of Things platform that collects sensor data from the cloud and develops IoT applications. It will allow us to visualize the evolution of our data and contains several applications that can react when the behavior of our data reaches a certain condition, such as sending an e-mail or a tweet to alert the concerned when the temperature exceeds a certain threshold.

In the next picture, we have a curve representing the received temperature values ​​is observed. To do this, and after registering on the platform, we create a channel for communication between the server of Thingspeak and our IoT object. A key is offered to us (API Key) to include it in our code and so that we can transfer our data from the IoT object through this channel.

![*ThingSpeak Platform*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Architecture/Images/visualisation_thingspeak.png "ThingSpeak Platform")

### Platform Twilio 
www.twilio.com is a platform that offers APIs for voice calls, sending SMS messages and many other features. We used it in our environment for sending SMS. Below is an example of a message received.

![*Twilio Message*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Architecture/Images/twilio.png "Twilio Message")

## Server Apache 

Our communications are done with the HTTP protocol. On our central Raspberry Pi node, used as a local server, we installed Apache 2 as a web server.

## Connexion
Of course to establish all the different connections we will need to use the code files available in the code section of the platform [*`IoT Platform Code`*](https://github.com/AbdramCoulby/IoT-Standard-Platform/tree/master/Codes)