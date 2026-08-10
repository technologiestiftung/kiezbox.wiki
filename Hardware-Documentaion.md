# Kiezbox Core

![image.png](uploads/07928ed3ff29e4a536c778a6f19a0b74/image.png){width=337 height=194}

The Kiezbox core is the centrepiece of the Kiezbox project. It comprises several hardware components, above all a **Banana Pi network router** and a micro controller, that interact with each other to provide a public WIFI network for citizens in the event of a power outage and to enable communication with critical infrastructure operators in the city. We use two mesh networks, in the event of a crisis we mainly use a wireless local network, for monitoring we use a low-power wireless network protocol.

**_Various sensors_** are connected to the Heltec Wireless Stick Lite V3 for monitoring and data collection. Since the Kiezbox Core is located outdoors, internal temperature and relative humidity are monitored using an AM2302 / DHT22 sensor. External temperature is measured with a DS18B20 sensor.

As the Kiezbox Core is designed to operate autonomously, **monitoring the battery status is essential**. The Victron MPPT 75/15 charge controller is used to track solar power input, battery voltage, and other key parameters via a serial interface.

Components of the Kiezbox Core:
![image](https://github.com/user-attachments/assets/a46d18c1-2a4f-418d-875a-e50ea386d53e)

- Victron SmartSolar MPPT 75/15
- 12V 100Ah LiFePO4 battery
- 130W monocrystalline solar panel
- Banana Pi BPI-R3 router
- Heltec Wireless Stick Lite V3
- Custom board with sockets for microcontroller and sensor interfaces (DHT22, DS18B20, RTC DS3231, Victron)
- Solar panel mounting and pole mount
- Plate stand with antenna mounting and weighting
- Outdoor electrical cabinet

## Wiring of Kiezbox Core

Here you can see the connections of the individual components to the microcontroller. ![image](https://github.com/user-attachments/assets/4ec662f9-efb7-4416-a922-a79be8de4c6b)


## Electronic Components of Kiezbox Core

### Level shifter

This level shifter is necessary to reduce the data read from the Victron charge controller, which is sent at 5V, to 3.3V so that the microcontroller can read it without damage. Supports 6V–24V panels, charges 3.7V LiPo batteries via solar or USB. Features MPPT, 5V/1A output, and safety protections. We need it to read the data from the Victron charge controller.

### AM2302 / DHT22

The AM2302 is used here to monitor the temperature and humidity in the Kiezbox Core.

The following Arduino libraries are required:

- DHT sensor library
- Adafruit Unified Sensor Lib

### DS18B20

The DS19820 has the task of measuring the outside temperature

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

### Banana Pi Router 3, 4x 2GHz, 2GB, 5x 1 Gbit

The Banana Pi is used as the WLAN router and the open source programme OpenWrt is installed as the software; the instructions can be found at [here](https://github.com/technologiestiftung/kiezbox).

#### 12 V DC INPUT

The power supply for the Banana Pi is connected here to the screw terminals. The Banana Pi requires 12 V DC and may draw up to 2 A, depending on the load.

#### Versorgung Banana Pi
This is where the Banana Pi is connected.
 

### Wlan Antennas

An antenna with the 5 GHz frequency band is used for dialling into the Kiezbox. This antenna is aligned so that people down on the street can log in, for example, and directional radio antennas with the 2.4 GHz frequency band are used to maintain the connections to the other Kiezboxes.

### Heltec Wireless Stick Lite V.3

The Heltec microcontroller takes over the monitoring and management for switching to crisis mode. The Meshtastic software, which is also open source, is installed on the Heltec. The instructions can be found [here](https://github.com/technologiestiftung/kiezbox).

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

This still needs to be prepared, it requires holes for the coaxial pigtail RG-178, 25cm, U.FL plug to N socket for the different antennas, LoRa and WLAN, as required. ![image](https://github.com/user-attachments/assets/c38f9c67-7fe4-4329-ab5c-e62da04f8fd7)

In addition, two further holes are required, one for the sensor DS18B20 and one for the solar cable. ![image](https://github.com/user-attachments/assets/66baa14c-9d33-41d6-ba4a-2337fcdf1e96)

## Installation & Mounting

To ensure that the Kiezbox Core can be set up without major changes to the surroundings, it was decided to use a pole mount that is weighted down with concrete slabs, here we use DUR-line Herkules 4-Plattenständer Feuerverzinkt. This means that the Kiezbox can be set up anywhere that is flat without any problems, drilling or similar.

The Spelsberg GEOS MSS-50 mast clamp set is used to fasten the switch cabinet to the mast, and a roof protection mat is used to protect the roof, which is placed under the switch panel support, we use DUR-line DM XL - 105x105cm - Dachschutzmatte.

If you want to install several antennas, you can use a mast extension, here A.S.Sat 38250 hot-dip galvanised steel mast extension (50 cm, 38 mm) is used

# Kiezbox Sensormodul

During multiple presentations of the Kiezbox project in Berlin, visitors were asked which data is important to them personally to increase their liveability. It turned out that health dates came first. It was therefore decided that particulate matter, noise, and temperature, among other things, should be measured so that the data can provide added value.

Components of the Kiezbox Sensormodul:

- A Solar Power Management Modul für 6V\~24V Solar Panel
- One LiPo 10000 mAh battery
- A 10 W, 12 V monocrystalline solar module
- A Heltec Wireless Stick Lite V.3
- Board with a socket for the microcontroller and as interfaces with sensors (BME680, SDS011, RTC DS3231, Mems microphone IM72D128V01)
- Solar panel holder
- Sensor module holder

## Wiring of the Kiezbox Sensormodul

Here you can see the connections of the individual components to the microcontroller. ![image](https://github.com/user-attachments/assets/c4fb3f92-c9d7-44ab-97a9-04c314ca762b)

## Electronic Components Circuit

### Heltec Wireless Stick Lite V.3

see Kiezbox Core

### Solar Power Management Modul

This solar power management module is designed for 6V\~24V solar modules. It can charge a 3.7V Li battery via the solar panel or USB port and provides a regulated output of 5V/1A. The module has an MPPT (Maximum Power Point Tracking) function and multiple protection circuits so that it can operate with high efficiency, stability, and safety. It is suitable for solar-powered, low-power IoT, and other environmental protection projects.

On the backside is a switch, where u have to choose what Solarpanel u are using.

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

First pictures of the sensor module The sensor module consists of three levels. The sensors are on the lowest level for the simple reason that the holes from the housing are at the bottom. ![image](https://github.com/user-attachments/assets/642f693b-e403-4575-b638-aaf7b4f8c985)

The battery is located on the second floor. ![image](https://github.com/user-attachments/assets/d5ba67bd-052e-4df6-afc8-0a9d3f49d316)

And on the first floor is the microcontroller. ![image](https://github.com/user-attachments/assets/d0a875d9-f404-460b-a7cc-b0ce37bffb52)

With its modular design and resilient architecture, the Kiezbox system is built to ensure reliable communication and data access during crises.

![WhatsApp Image 2025-12-05 at 10.24.09 \(1\).jpeg](uploads/41847c226b845a7c5ac96453f02b241a/WhatsApp_Image_2025-12-05_at_10.24.09__1_.jpeg){width=450 height=600}

Here you can see the finished module with housing

![WhatsApp Image 2025-12-05 at 10.22.19.jpeg](uploads/587375ef97aae8ea15a0618a216b0ebb/WhatsApp_Image_2025-12-05_at_10.22.19.jpeg){width=800 height=600}

Here, you can see the sensor module attached to the Kiezbox Core's bracket. However, it should be noted again that the Sensormodule does not have to be directly at the location of the Kiezbox core.