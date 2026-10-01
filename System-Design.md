# Kiezbox System Design

> [!CAUTION]
> The system design documents are currently reworked and moved here from the
> internal documentation (WIP). The overall document structure needs improvement.
> Spell check pending.

## The Kiezbox 2.0 Project

Kiezbox 2.0 was initially developed as part of the pilot project `Smart City Berlin`
, which ist part of the broader strategy `Gemeinsam Digital: Berlin.`. This is
important, as a lot of the design decisions resulted in direct or indirect constrains
from the parent project.

The project was proposed because a first prototype had already generated interest
and demonstrated potential. At that time, it was still based on a single development
board and a web application running on the local Wi-Fi network.

Some of the later design changes were influenced by potential
future continuation opportunities of the project.

The official project time frame was between 02/2023-07/2025. Kiezbox is still under
active development by [Technologiestiftung Berlin](https://www.technologiestiftung-berlin.de/).

### Project goals and conditions

Main goal of the project is to provide some accessible form of communication
during a long term power outage. A secondary goal is to collect usefull sensor readings
as open data, to be used in other research project's and/or to improve the digital
representation of city or municipality.

Close exchange was maintained with the relevant authorities and different emergency
services to ensure the system’s practical usability.

The main reason behind the Project:
A large Scale power outage for multiple days currently results in a total loss of communication
capability for the average individual and most organisation.

Current situation during power outage:
- internet (via dsl, cable or fiber) is affected by power outage
- mobile internet via cellular is affected by the power outage
- public Wi-Fi is affected by power outage
- public emergency telephones have been removed mostly and were already rare
- very limited capacity of amateur radio and official emergency radio services

Consequences of the current situation:
- individuals can't reach emergency services through emergency calls
- authorities can't inform citizens effectively
- individuals can't contact relatives or friends (e.g. for basic information exchange or ask for assistance )

Proposed solution: 
Offer public access point system based on Wi-Fi, which continues to function and preserve 
limited communication during a power outage. Indivigual nodes providing these services are
placed on strategic buildings and communicate through a wireless mesh network.

Proposed functionality overview:
- only available during emergency operation
    - exchange text based emergency messages with emergency services
    - relay official disaster information from the authorities
    - allow free communication betweeen individuals (e.g. to coordinate community assistance)
    - capture data to improve the real-time assessment of the emergency situation
    - providing an emergency panic button for high-risk groups (optional)
- permanently available
    - system provides telemetry and monitoring
    - the collected sensor data is available as open data
    - providing information to citizens via street-level displays (optional)

Proposed technical capabilities and constrains (no specific order): #TODO: sort and clean up
- single microcontroller, with external LoRaWAN and Wi-Fi or Wi-Fi HaLow module
- self sufficient power supply and reasobably energy efficient
    - battery with power supplied by solar or wind
- resilient mesh network communication between individual nodes
- the power outage situation should be detected automatically and emergency mode activated
- current news and information regarding the emergency should be entered dynamically by the authorities
- potential direct connection to a government building with emergency power supply (e.g. a fire department station)
- cost effective design and scaleable architecture
- suitable for outdoor use
- provided services should be accessible
    - vulnerable groups should receive special attention
- semi modular system design to adapt to local conditions and component availability
- collection of relevant sensor data through LoRa(WAN) (temperature, humidity, precipitation, noise, airborne particulate matter and others)
    - a periodic, coordinated waking pattern with intervening periods of sleep is proposed
- emergency communication should be available for at least four days at any point in time
- all soft- and hardware developed must be open source
- good documentation should allow reproduceability and continued collaborative development
    - development should be enabled for other municipalities as well es interested individuals
- used software components must be open source
- all hardware compoenents should be available with as few restrictions as possible
- low maintenance

The project scope also included additional tasks, which were not directly relevant to the technical
implementation, so not all project details are listed here.

An additional 'sensor only' version of the kiezbox device was proposed and developed,
which focuses on data collection but lacks most of the emergency capabilities.

## Technology selection an evaluation

### Components and modularity

Initially the focus was on using a single microcontroller or microprocessor/SBC
to provide all of the functionality.
After evaluating the radio technologies and selecting Wi-Fi for providing the data
network, the design shifted to a multiple controller/component setup.
This was necessary as the higher power requirements made power management more important.
The design was split into the compoenents `(out-of-band) management controller` and
`(service) router`.

The management controller should be active all the time and respond to commands from the
managing entity in real time, which could be some local authority.

#### Initial hardware

In the first part of the project the system followed the initial prototype relatively closely.
However, the hardware was unable to meet the specified requirements and was almost entirely replaced.

The following compoenents were used initially:
- Raspberry Pi Zero W
- separate LoRa Module
- additional extenal Wi-Fi interface connected via USB
- external powerbank and limited management

#### Router selection

To meet the project requirements the router hardware has to meet the following requirements:
- stable OpenWrt support
- Wi-Fi 6 (+)
    - good vendor linux driver and firmware support
    - good AP support (good number of connected stations)
    - good 802.11s support
- dual band Wi-Fi
    - physical antenna conncections (best one per RF chain)
    - at least three RF chains available for mesh Wi-Fi
    - at least one RF chain available for client Wi-Fi
- USB 2.0 (+) host interface
    - used for communication with the management controller
- 1Gbit (+) ethernet interfaces
    - at least one port for uplink connections
    - at least one port for additional local connections
- low average power consumption (<10W)
    - including all components and wireless interfaces
- generally available (consumer) hardware

The [OpenWrt table of hardware](https://openwrt.org/toh/start), the [device database of the
FCC](https://fccid.io/), [WikiDevi](https://wikidevi.wi-cat.ru/Main_Page) and other ressources
were consulted to determine which devices meet these requirements.

List of devices meeting (most) of these requirements:
- Sinovoip Bananpi R3
    - currently used
- GL.iNet MT-3000
    - only used for testing
    - not enough antenna connections
- GL.iNet Flint 2 (GL-MT6000)
    - untested but generally suitable
- Cudy WR3000P/WR3000H v1
    - untested but generally suitable
- Cudy TR3000
    - untested but generally suitable
- Acer Predator Connect W6x / AX5400
    - untested but generally suitable
- ASUS TUF-AX4200
    - untested but generally suitable
- Acer Predator Connect W6d
    - untested but generally suitable

The focus was set on devices with mediatek chipsets, as these gave promising results in the
initial test phase.

#### Management controller selection

#TODO: expand

- meshtastic compatible device
- devboard form factor

#### Additional component selection

#TODO: expand

##### Sensors

- energy efficient sensor preferred
- I2C interface preffered

### Radio Technology

In the first half of the project focus was on low bandwidth technologies like LoRa
and Wi-Fi HaLow. After revising the requirements in collaboration with the emergency call
dispatchers of the local fire department the focus shifted onto slighty higher bandwidth
Wi-Fi to meet emergency voice call requirements.

To meet the monitoring and power management requirements at the same time, a combination
of both a LoRa mesh and Wi-Fi mesh was selected. The monitoring and management is handled
by the management controller and communication is done over the LoRa Mesh.
The LoRa mesh is therefore permanently active.
User data communication, like emergency calls and emergency information is handled by the router,
which is providing communicatoin through the Wi-Fi mesh.
The Wi-Fi mesh and power to router itself can be controlled by the management controller.

Evaluated technologies:
- LoRa WAN or Mesh
- Bluetooth (Mesh)
- Wi-Fi
- Wi-Fi HaLow
- Sattelite
- Other modulations
    - on UHF band 433 MHz (ISM-Band Region 1), 868 MHz (SRD-Band Europe)
    - on 2.4Ghz or 5GHz

#### LoRa connection

The LoRaWAN gateway centered topology was not suitable for this project,
as gateway power consumption is just too high and the topology is not that
resilient.

##### LoRa mesh

Multiple LoRa mesh protocols and firmwares were evaluated.

As the management controller has to be a standalone device:
- the full communication stack of has to be running on the controller
- at least some custom code/thread has to be running in the firmware for handling the kiezbox specific management tasks

At the project stage where the protocol was selected only Meshtastic was
providing a reasonable way to communicate directly with the mesh, without
and additional device connected and also easily run custom code.

LoRa mesh protocols evaluated:
- Meshtastic
- Meshcore
- Reticulum/RNode

#### Wi-Fi connection

Directional Wi-Fi antennas between the nodes are used to reduce interference
and allow for the desired range between nodes.

##### Mesh Wi-Fi

The Wi-Fi mesh is based on 802.11s and currently uses
[B.A.T.M.A.N. Advanced](https://www.open-mesh.org/projects/batman-adv/wiki).
Gateway selection is currently static, as the test setup scale was limited.
Further experiments with other mesh routing protocols (HWMP, babel,..) were done
and are planned.

##### Client Wi-Fi

The client Wi-Fi is an isolated network, with local DHCP server on the router.
Masquerading on IPv4 is used on connections from the client Wi-Fi into the mesh or
uplink network.

### Emergency application

#TODO: expand

- PWA
- locally served with TLS
- captive portal
- providing emergency information
- providing emergency call capability

### Data Network topology

#TODO: expand

### Information distribution

#### Current emergency information

- real time emergency information can currently only set though broadcast messages through the LoRa mesh
- information distribution through the Wi-Fi mesh is being evaluated

### Emergency call setup

Calls are handled in the local telephony server on the router first.
Emergency calls are routed to a SIP provider and reach the emergency call center
through the public telephone network (PSTN).
Direct connections to an the emergency call center are possible, as there is a
fully fledged telephony server on the router, but currently not implemented.

### Uplink network connections

#TODO: expand

- existing internet connection on site
- existing private network on site
- sattellite internet connection
- cellular networks (internet or private)

### System security

#### Software security

- Firmware and package updates are signed
- Wi-Fi mesh is encrypted with a project specific key using WPA3-SAE

#### Physical security

The physical security boundary is the casing of the device.
There are no explicit mechanism in place to protect device intergrity or contained secrets
after physical access to the management controller and service router is aquired.

Other parts of the system were designed to contain the impact of single device compromise:
- application communication is additinally encrypted on application layer
- on device credentials have a limited scope