# Welcome to the HAN-Interface project decsription

This project implements an interface (software & hardware) to the smart electricity meters of the manufactures "KAIFA" and "Honeywell". It uses the HAN ("home area network") interface to read the various registers of the meter. The decoded data can be output via MQTT protocol or via two [S0-Interfaces](https://de.wikipedia.org/wiki/S0-Schnittstelle)

## Overview 

The implementation is based upon the description of the ["technische Beschreibung der Kundenschnittstelle"](https://www.salzburgnetz.at/content/dam/salzburgnetz/dokumente/stromnetz/Technische-Beschreibung-Kundenschnittstelle.pdf) by the Salzburg AG. 



## Hardware

The hardware platform is build around an ESP32-µC, uses am M-Bus-Interface-IC, a DC-DC converter, some LEDs and and two outputs. 


### connectors
* RJ12 Interface for connection to HAN-connector (RJ12) of the meter
* 2 plugable screw-terminals for connection of the S0-Interfaces 
* various pinheaders for programming an debugging purpose

### power supply
The PCB is M-Bus-powered via an onboard DC-DC-converter and does not need any additional power supply. An M-Bus master delivers up to about 36 V to the slaves. According to the [M-Bus specification](https://m-bus.com/documentation-wired/04-physical-layer) a slave is allowed to draw up to 100 mA of current in the case of failure:\
_"In order to maintain correct operation of the bus in case of a short circuit of one of the slaves as mentioned before these must have a protection resistor with a nominal value of (430± 10)W in their bus lines. This limits the current in the case of a short circuit to a maximum of 100 mA (42 V / 420 W ), and reduces the energy converted into heat in the bus interface."_\
This maximum rating is used to power the PCB. 

### schematic
The schematic is no rocket sciences and was designed straight forward based upon the application schematics of the various parts.

### PCB
The PCB (and schematic) was designed using KICAD and was manufactured at an PCB-Board-House. Because of some parts (ESP32-Module) a reflow-oven was used to put together the circuit. Here are two photos of the populated pcb: 

**Top view**
<p align="center">
<img src="https://github.com/baamhittn/han/blob/main/wiki/pcb_top.jpg" width="50%" height="50%">
</p>

**Bottom view**
<p align="center">
<img src="https://github.com/baamhittn/han/blob/main/wiki/pcb_bottom.jpg" width="50%" height="50%">
</p>

## Software

The application firmware is written in C and uses the [ESP-SDK](https://www.espressif.com/en/products/software/esp-sdk/overview) by Espressif Systems. The code parses the PDU from the M-BUS-Interface an decodes and decrypt the payload. At this point the read data can be sent as a Json-object using the MQTT-protocol-implentation or just be ouput on the serial port.  
To consider:
* Coding is not my daily work - please be indulgent for this work although
* the firmware is a proof of concept and does it job as aspected but 
* quite a bit of work has to be done to finish the code.

***


