Welcome to the openpilot wiki!

Messaging.
All important data is communicated between processes by using messages.
The messaging is driven by zmq. selfdrive/messaging.py start the messaging process.

The layout of the messages is defined in /cereal/log.capnp and car.capnp
Every message uses an unique port number, defined in selfdrive/service_list.yaml.
selfdrive/services.py is using this file.

A message has 1 publisher and 0,1 or more subscribers.
The yaml file lists the publihers and subscribers.

A cloudlog prints a text and stores it in ipc://tmp/logmessage
selfdrive/logmessaged.py reads this file and publishes the Logmessage zmq message
Severe erros (more than info) are sent to logentries which is a central cloudbased logging database.

selfdri ve/loggerd/publish_log.py uploads messages to a website of your choice.
selfdrive/loggerd/upload.py compresses files and uploads them to api.commadotai.com/

 