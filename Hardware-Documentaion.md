# Introduction

The Kiezbox hardware is designed around a few core principles that make it easy to build, maintain, and keep running:

- **Repairability first** — using a THT (through the hole) components to increase repairability.
- **Modular setup** — components are arranged in a module-like layout.
- **Commodity parts** — mostly commodity and off-the-shelf components.
- **Energy autonomy** — can last for at least 4 hours without a power supply.

> [!NOTE]
> The hardware documentation is split into two modules: the **Kiezbox Core**, which provides the emergency WiFi network and crisis communication, and the **Kiezbox Sensormodul**, which measures environmental data such as temperature, particulate matter, and noise. The Sensormodul is not maintained anymore and highly outdated.

--- 
# Kiezbox Core

<img src="uploads/Kiezbox_Core.png" alt="Kiezbox Core" style="max-width: 100%; height: auto;" />

The Kiezbox Core is the centrepiece of the Kiezbox project. It comprises several hardware components, above all a **Banana Pi network router** and a micro controller, that interact with each other to provide a public WIFI network for citizens in the event of a power outage and to enable communication with critical infrastructure operators in the city. We use two mesh networks, in the event of a crisis we mainly use a wireless local network, for monitoring we use a low-power wireless network protocol.

**_Various sensors_** are connected to the Heltec Wireless Stick Lite V3 for monitoring and data collection. Since the Kiezbox Core is located outdoors, internal temperature and relative humidity are monitored using an AM2302 / DHT22 sensor. External temperature is measured with a DS18B20 sensor.

As the Kiezbox Core is designed to operate autonomously, **monitoring the battery status is essential**. The Victron MPPT 75/15 charge controller is used to track solar power input, battery voltage, and other key parameters via a serial interface.

Components of the Kiezbox Core:
<img src="uploads/Kiezbox_Core_Components.png" alt="Kiezbox Core components" style="max-width: 100%; height: auto;" />

- Victron SmartSolar MPPT 75/15
- 12V 100Ah LiFePO4 battery
- 130W monocrystalline solar panel
- Banana Pi BPI-R3 router
- Heltec Wireless Stick Lite V3
- Custom board with sockets for microcontroller and sensor interfaces (DHT22, DS18B20, RTC DS3231, Victron)
- Solar panel mounting and pole mount
- Plate stand with antenna mounting and weighting
- Outdoor electrical cabinet

## Custom PCB (Kiezbox Core)

Two hardware revisions of the custom Kiezbox Core board — with sockets for the microcontroller and sensor interfaces (DHT22, DS18B20, RTC DS3231, Victron) — have been built and tested so far. The board and schematic design files are open source and can be found in the kiezbox-hardware repository.

### v1.0
- Features a 100Ah 12V LiFePO4 battery
- no satellite connection
- Design files (KiCad): [kiezbox-core/version_1.0](https://github.com/technologiestiftung/kiezbox-hardware/tree/main/kiezbox-core/version_1.0)

<img src="uploads/Kiezbox_PCB_1.0.jpg" alt="Kiezbox Core PCB version 1.0" style="max-width: 100%; height: auto;" />

### v1.1
- Features a 200Ah 24V LiFePO4 battery
- has satellite connection in order to run a Starlink Mini antenna
Design files (KiCad): [kiezbox-core/version_1.1](https://github.com/technologiestiftung/kiezbox-hardware/tree/main/kiezbox-core/version_1.1)

<img src="uploads/Kiezbox_PCB_1.1.jpg" alt="Kiezbox Core PCB version 1.1" style="max-width: 100%; height: auto;" />


## Electronic Components of Kiezbox Core

### Heltec Wireless Stick Lite V.3

The Heltec microcontroller takes over the monitoring and management for switching to crisis mode. The Meshtastic software, which is also open source, is installed on the Heltec. The instructions can be found [here](https://github.com/technologiestiftung/kiezbox).

### Banana Pi Router 3, 4x 2GHz, 2GB, 5x 1 Gbit

The Banana Pi is used as the WLAN router and the open source programme OpenWrt is installed as the software; the instructions can be found at [here](https://github.com/technologiestiftung/kiezbox).
 
### Level shifter

This level shifter is necessary to reduce the data read from the Victron charge controller, which is sent at 5V, to 3.3V so that the microcontroller can read it without damage. Supports 6V–24V panels, charges 3.7V LiPo batteries via solar or USB. Features MPPT, 5V/1A output, and safety protections. We need it to read the data from the Victron charge controller.

### AM2302 / DHT22

The AM2302 is used here to monitor the temperature and humidity in the Kiezbox Core.

The following Arduino libraries are required:

- DHT sensor library
- Adafruit Unified Sensor Lib

### DS18B20

The DS18B20 has the task of measuring the outside temperature.

The following Arduino libraries are required:

- OneWire
- DallasTemperature

### DS3231

The real-time clock is useful to provide the local data with a time. It is cheap and you can use it with a battery so that even if the ESP32 has lost power, the time is not lost.

Just so you know, the RTC used here is intended for use with a LIR2032 battery. If you want to use a CR2032 battery, as in our case, then a resistor must be removed. This is the resistor next to the diode above the SCL pin. The SCL pin, where there are only the following four pins, SCL, SDA, VCC, and GND. These are intended for connecting further components.

The following Arduino libraries are required:

- RTClib
- Adafruit BusIO

### Victron MPPT 75/15

The Victron charge controller is responsible for ensuring that the solar panel's power matches the battery. In addition, various parameters such as battery voltage, consumption of the connected loads, etc. are transmitted via the serial interface

#### Victron MPPT 75/15

This is where the data cable is connected to read the data from the Victron charge controller.

The following Arduino libraries are required:

- HardwareSerial

### Bananapi_switch

Since the BananaPi is only in operation in the event of a crisis, it can be switched on and off by the Heltec with GPIOs, and a CMOS NAND SR latch is also installed, which remembers the switching state.

#### CMOS-Vierfach-NAND -R/S-Latch

The latch stores the state of the GPIO. This means the Banana Pi can remain powered on even if the microcontroller is restarted or updated.

#### BC546/IRFU9024

Using the BC546 transistor and the IRFU9024 MOSFET, the Banana Pi can be switched on and off via the GPIOs

#### 12 V DC INPUT

The power supply for the Banana Pi is connected here to the screw terminals. The Banana Pi requires 12 V DC and may draw up to 2 A, depending on the load.

#### Power Supply Banana Pi

This is where the Banana Pi is connected.

### Wlan Antennas

An antenna with the 5 GHz frequency band is used for dialling into the Kiezbox. This antenna is aligned so that people down on the street can log in, for example, and directional radio antennas with the 2.4 GHz frequency band are used to maintain the connections to the other Kiezboxes.

#### DC 5V INPUT

This is where the 5V power supply for the microcontroller is connected. 5V DC and 1A.

#### SW1A SW_DPST_x2

This is the switch that can turn the 5V supply to the microcontroller on and off. It allows you to switch the entire Kiezboxcore on and off.

#### 1N4148

A diode that prevents current from flowing in the opposite direction.

### Battery

The 100 Ah LiFePO4 battery is used to bridge the time when there is no sunshine, and the large battery is also used to ensure that the Kiezbox is operational for four days at a time in the event of a crisis, regardless of the weather at the time.

## Assembly Components

### Electrical cabinet

To ensure that the components are safely protected from the environment, they are used in a control cabinet measuring 500x700x245 mm.

This still needs to be prepared, it requires holes for the coaxial pigtail RG-178, 25cm, U.FL plug to N socket for the different antennas, LoRa and WLAN, as required. <img src="uploads/Kiezbox_Core_Cabinet_Antenna_Holes.png" alt="Kiezbox Core cabinet antenna holes" style="max-width: 100%; height: auto;" />

In addition, two further holes are required, one for the sensor DS18B20 and one for the solar cable. <img src="uploads/Kiezbox_Core_Cabinet_Sensor_Holes.png" alt="Kiezbox Core cabinet sensor holes" style="max-width: 100%; height: auto;" />

## Installation & Mounting

To ensure that the Kiezbox Core can be set up without major changes to the surroundings, it was decided to use a pole mount that is weighted down with concrete slabs, here we use DUR-line Herkules 4-Plattenständer Feuerverzinkt. This means that the Kiezbox can be set up anywhere that is flat without any problems, drilling or similar.

The Spelsberg GEOS MSS-50 mast clamp set is used to fasten the switch cabinet to the mast, and a roof protection mat is used to protect the roof, which is placed under the switch panel support, we use DUR-line DM XL - 105x105cm - Dachschutzmatte.

If you want to install several antennas, you can use a mast extension, here A.S.Sat 38250 hot-dip galvanised steel mast extension (50 cm, 38 mm) is used

--- 

# Kiezbox Sensormodul

During multiple presentations of the Kiezbox project in Berlin, visitors were asked which data is important to them personally to increase their liveability. It turned out that health data came first. It was therefore decided that particulate matter, noise, and temperature, among other things, should be measured so that the data can provide added value.

Components of the Kiezbox Sensormodul:

- A Solar Power Management Modul für 6V\~24V Solar Panel
- One LiPo 10000 mAh battery
- A 10 W, 12 V monocrystalline solar module
- A Heltec Wireless Stick Lite V.3
- Board with a socket for the microcontroller and as interfaces with sensors (BME680, SDS011, RTC DS3231, Mems microphone IM72D128V01)
- Solar panel holder
- Sensor module holder

## Wiring of the Kiezbox Sensormodul

Here you can see the connections of the individual components to the microcontroller. <img src="uploads/Kiezbox_Sensormodul_Wiring.png" alt="Kiezbox Sensormodul wiring" style="max-width: 100%; height: auto;" />

## Electronic Components Circuit

### Heltec Wireless Stick Lite V.3

see Kiezbox Core

### Solar Power Management Modul

This solar power management module is designed for 6V\~24V solar modules. It can charge a 3.7V Li battery via the solar panel or USB port and provides a regulated output of 5V/1A. The module has an MPPT (Maximum Power Point Tracking) function and multiple protection circuits so that it can operate with high efficiency, stability, and safety. It is suitable for solar-powered, low-power IoT, and other environmental protection projects.

On the back side is a switch, where you have to choose which solar panel you are using.

### BME680

The Bosch BME680 measures humidity, air pressure, temperature, and air quality. It has a digital I2C/TWI and SPI interface. We use I2C.

The following Arduino libraries are required:

- Adafruit BME680 Library

### SDS011

The SDS011 particulate matter sensor can measure PM2.5 and PM10. PM2.5 particles are smaller than 2.5 micrometers and PM10 particles are smaller than 10 micrometers. As far as health is concerned, PM2.5 is more interesting as it can penetrate deeper into the body. About the sensor, it should also be mentioned that at high humidity the measured values are no longer as accurate. Nevertheless, the sensor can be used to show trends.

The following Arduino libraries are required:

- lewapek - Nova Fitness Sds dust sensors library

### RTC DS3231

see Kiezbox Core

### Mems microphone (Planned)

Used for environmental noise detection. MEMS (Micro Electro Mechanical Systems) microphones contain a tiny pressure sensor that converts acoustic signals into electrical signals. We want to use this microphone to measure environmental noise (not realised yet).

## Assembly components

### Electrical cabinet

All the components are housed in a small, water-protected cable junction box, which is used here: OBO Bettermann BETTERMANN T 160 cable junction box, IP66, 190 x 150 x 77 mm, light grey. Hensel DK MB 1 mast is mounted on this for attachment to masts.

### Solar Panel

We use a monocrystalline 12 V solar panel with 10 W to supply power, charge the battery and the sensor module.

To mount the solar panel, a wall-mast mounting set for 5-10 W modules is used here. For larger pole circumferences, a universal vertical pole mount for surveillance cameras, 3-loop stainless steel corner mount is also used.

## Current Prototype

First pictures of the sensor module The sensor module consists of three levels. The sensors are on the lowest level for the simple reason that the holes from the housing are at the bottom. <img src="uploads/Kiezbox_Sensormodul_Sensors_Level.png" alt="Kiezbox Sensormodul sensors level" style="max-width: 100%; height: auto;" />

The battery is located on the second floor. <img src="uploads/Kiezbox_Sensormodul_Battery_Level.png" alt="Kiezbox Sensormodul battery level" style="max-width: 100%; height: auto;" />

And on the first floor is the microcontroller. <img src="uploads/Kiezbox_Sensormodul_Microcontroller_Level.png" alt="Kiezbox Sensormodul microcontroller level" style="max-width: 100%; height: auto;" />

With its modular design and resilient architecture, the Kiezbox system is built to ensure reliable communication and data access during crises.

<img src="uploads/Kiezbox_Sensormodul_Housing.jpeg" alt="Kiezbox Sensormodul housing" style="max-width: 100%; height: auto;" />

Here you can see the finished module with housing

<img src="uploads/Kiezbox_Sensormodul_Dachterrasse.jpeg" alt="Kiezbox Sensormodul on the roof terrace" style="max-width: 100%; height: auto;" />

Here, you can see the sensor module attached to the Kiezbox Core's bracket. However, it should be noted again that the Sensormodule does not have to be directly at the location of the Kiezbox core.
