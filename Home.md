# Welcome to the HAN-Interface WIKI

This project implements an interface (software & hardware) to the smart electricity meters of the manufactures "KAIFA" and "Honeywell". It uses the HAN ("home area network") interface to read the various registers of the meter. The decoded data can be output via MQTT protocol or via two [S0-Interfaces](https://de.wikipedia.org/wiki/S0-Schnittstelle)

## Overview 

The implementation is based upon the description of the ["technische Beschreibung der Kundenschnittstelle"](https://www.salzburgnetz.at/content/dam/salzburgnetz/dokumente/stromnetz/Technische-Beschreibung-Kundenschnittstelle.pdf) by the Salzburg AG. 

The hardware platform is build around an ESP32-µC, uses am MBus-Interface-IC, a DC-DC converter, some LEDs and and two outputs. 
The application firmware is written in C and uses the [ESP-SDK](https://www.espressif.com/en/products/software/esp-sdk/overview) by Espressif Systems.

## Hardware



### Top View of PCB
<p align="center">
<img src="https://github.com/baamhittn/han/blob/main/wiki/pcb_top.jpg" width="50%" height="50%">
</p>

### Bottom View of PCB
<p align="center">
<img src="https://github.com/baamhittn/han/blob/main/wiki/pcb_bottom.jpg" width="50%" height="50%">
</p>

## Software

***


