# The Implemented IoT Architecture

Since Thingspeak is an online platform that is not under our control, if there is a malfunction of the platform we decided to opt for the implementation of a hybrid architecture.

Indeed to be able to ensure a high availability of our service and also to benefit from all our data stored and managed in local connection.

Arduino-based IoT objects send temperature data to the ThingSpeak Cloud, but most importantly sends this data to the central node that is the Raspberry Pi.

![*Architecture Plateform IoT*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Architecture/Images/architecture_iot.png "Architecture Plateform IoT")

Our platform should work thanks to the codes available from the link [*`IoT Platform Code`*](https://github.com/AbdramCoulby/IoT-Standard-Platform/tree/master/Codes) and following the following flowchart:
 
![*Organigramme de l'algorithme*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Architecture/Images/algorithme_iot.png)

We can identify three sections in our system where there are treatments and actions: 
*  *At the object level :* there is an internal processing to determine if the value of the temperature exceeds the defined threshold and if it is the case the alarm rings and the red lamp comes on.
*  *At the central node :* where we collect the data, and we also configure functions of verification, availability to know if the data are always sent and if the values ​​are credible ('integrity'). If this is not the case, we send SMS messages to the user to inform him.
*  *At the Cloud level :* on ThingSpeak we have also configured the action of sending Tweets to the account dedicated to our IoT environment, the manager will be mentioned in the Tweet so that he receives a notification informing him that the temperature exceeds the defined threshold. 

The following figure shows an example: @aissam_out is my Twitter account and iot_account is the account that we have specified to ThingSpeak (ThingTweet) in https: // thingspeak.com/apps to be used as the sending account of tweets.

![*Notification*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Architecture/Images/notif.png "Notification")

## Central Node 
The Raspberry is the most powerful node so we installed it on Apache 2 which will serve us as a local server. This server will have the function of storing the temperature data locally but also to make processes to know to inform on the integrity of the data or to check if the connected objects still send data (periods of unavailability).

We will put the folder named iot that will contain the files that will perform these different tasks in the Apache root folder: / var / www / html.

![*Central Node*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Architecture/Images/noeud.png "Central Node")

we will use the files : 
*  *Temperature Data :* this file contains the implementation of two other files called *code.php* and *code2.php* that take care of receiving the temperature data sent respectively by the objects based on the Arduino UNO and on the Arduino MKR1000 and store them in the text files data.txt and data2.txt.

File Link : [*`Temperature Data Program`*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Codes/Temperature_codes.md)

*  *Things Program :* It is a file written in Python language that does many very important tasks. It retrieves the last data stored in the data.txt and data2.txt files and calculates the average between both values ​​and sends the result to ThingSpeak. 

So on the cloud of the latter, we can read the data transmitted by the objects and also the value sent by central node. Thus, according to the reading of the three curves, one can have an idea of ​​the average temperature prevailing in the room where the objects are placed.

The Things.py file should be started when starting the Raspberry Pi. To do this, here's what to do:
>	Make the script executable : sudo chmod +x /home/pi/things.py

>	Edit the file /etc/rc.local : sudo nano /etc/rc.local

>	Add before exit 0 : python /home/pi/things.py

File Link : [*`Things.Py Program`*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Codes/Things.py)

The Things.py file also uses two other python files msg.py and dispo.py to execute.

*  *Mgs Program :* This file is used to send alert messages through the site www.twilio.com. We used the appropriate libraries to use the twilio API to send SMS messages to the temperature controller to indicate if the temperature sent by each object exceeded the defined threshold and if the difference between the two temperatures exceeds a certain set value as this would indicate an integrity problem. 

*  *Dispo Program :* The purpose of this file is to check the availability of the service. It must send SMS to report if there is one Arduinos that does not send any data. To do this, it reads the number of lines of each of the files data.txt and data2.txt and if after one or more executions of the file things.py the number of lines of one of these files remains constant then it means that the corresponding Arduino is no longer sending data. 

File Link : [*`Msg_and_Dispo.py Program`*](https://github.com/AbdramCoulby/IoT-Standard-Platform/blob/master/Codes/Msg_and_Dispo.py)


