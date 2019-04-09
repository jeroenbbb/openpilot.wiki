**Hardware**

Normally, the software runs on a EON dashcam, running NEOS (like Robot OS, based on Linux) and the dashcam software chffr.
This hardware has storage and motion sensors.
A Panda OBD-II connector is required to communicate with the CAN interface of a car. It also has an GPS
A Giraffe is required to communicate with the radar.
A parameter is available to skip the Panda: IsPandaAbsent

**Start processes**
selfdrive/manager.py will first compile and load all modules.
It then starts all basic processes:
- pandad to check on the panda software and perform updates. This process ends
- boardd can be started after panda is finished. Boardd sends the health message (data on the Panda/CAN connection)
- thermald to check cpu temp and available diskspace
- gpsd to generate location message
- geofence
- logmessaged

Thermald also checks if the car has been started. If yes, this is signalled in the thermal message and manager.py will start extra processes like radard, calibrationd, controlsd, orbd.



**Messaging.**

All important data is communicated between processes by using messages.
The messaging is driven by zmq. selfdrive/messaging.py start the messaging process.

The layout of the messages is defined in /cereal/log.capnp and car.capnp
Every message uses an unique port number, defined in selfdrive/service_list.yaml.
selfdrive/services.py is using this file.

A message has 1 publisher and 0,1 or more subscribers.
The yaml file lists the publishers and subscribers.

A cloudlog prints a text and stores it in ipc://tmp/logmessage
selfdrive/logmessaged.py reads this file and publishes the Logmessage zmq message
Severe errors (more than info) are sent to logentries which is a central cloudbased logging database.

selfdrive/loggerd/publish_log.py uploads messages to a website of your choice.
selfdrive/loggerd/upload.py compresses files and uploads them to api.commadotai.com/

**GPS**
OP uses the internal GPS of the EON (dashcam) and might use an external GPS. GPSD is the standard Linux module to read GPS stuff. I could not find where the GPS and external GPS messages are generated in OP.
The Rpi version of OP uses gps.py to generate the GPS message from an external GPS. The GPS message has position, speed, accuracy and might have height (depends on the GPS hardware).

**Location data**
openmaps is used to read street name and some basic info on the street type. mapd/mapd.py reads tge GP Sinfo and openmaps and generates the liveMapData message.



