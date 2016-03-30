# Documentation

##Introduction
This software is primarily used to distribute Asterisk events such DeviceStateChange between Asterisk servers.

There is two possible configurations:
* Broker - Broker connects to each Asterisk server ZMQ AMI events port. In this configuration the Borker must be able to connect to each of Asterisk servers.
* Client / Server - here every Asterisk server has ZMQ Agent running locally that connects to Asterisk ZMQ AMI events port and re-transmits AMI events to ZMQ Server which in turn publishes these events to all connected Agents which in turn send AMI Set(DEVICE_STATE) command to Asterisk ZMQ commands port.

## Common installation
You need Python2.7. 

Create a virtual environment