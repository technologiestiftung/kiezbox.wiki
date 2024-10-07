# Configuration

The project is developed with a focus on adaptability. So most of the general project parameters can be configured and adapted to the local instance of the project.

## Configuration structure

In order to structure the Kiezboxes logically and within the network, they are given a unique identifier. This is made up of several parts:

- prefix: Short prefix that identifies the project and/or the city or area > default: ‘kb’
- state: State of the Kiezbox (test, production, etc.) > default ‘u’
- district ID: Identifier for the district or sub-area in which the box is located (two-digit hexadecimal 00-fb) > default: ‘00’
- box ID: Unique identifier for the box within the district (two-digit hexadecimal 00-fb) > default: ‘00’

The individual parts can be combined to form a unique global identifier:

- Default: `kb-u-00-00`

Example for one of the neighbourhood boxes of the project ‘kb’ in Berlin. A test hardware in state ‘t’. With district ID ‘71’ for Schoeneberg and box ID ‘01’.

- Example: `kb-t-71-01`

Further parameters that can be configured for the project:

- SSID: The SSID that is used for the public WiFi network
- name: long name of the project, which is used in descriptions
- PSK: used for the encryption of the WiFi mesh network
- password: hash of the default password for administration of the devices

## Special districts

### District ‘fe’ (254)

This district spans the entire network and is intended as a management network.

### District ‘fd’ (253)

This district spans the entire network and is intended as backhaul network.

### District ‘fc’ (252)

This district is used for clients in the local public WiFi network. Traffic from here to any other networks has to me masqueraded/natted.

# Operating Systems and Firmware

## Router Firmware

The router Firmware is based on OpenWrt and aims to make no changes to the OpenWrt core itself, but rather be a set of (prebuild) packages and configuration extension. There is also a bit of build automation used to make deployment easier.

## Management Firmware

The Firmware for the micro-controller, which is used for out-of-band management of the device is based on Meshtastic. Meshtastic already provides the LoRa Mesh implementation and software module structure. We aim to make no changes to the Meshtastic core (or at least none,that are not upstreamed), but rather provide the functionality through a meshtastic module and protobuf extension.

# Network structure

The network is divided into several segments to structure and separate the individual neighborhoods. There is also a network for managing the devices and one used as backhaul.

## Wi-Fi

### Mesh

The neighbourhood boxes establish a network with each other via [802.11s](https://www.cwnp.com/wp-content/uploads/pdf/802.11s_mesh_networking_v1.0.pdf). This is encrypted using a project-specific key utilizing WPA3-SAE. The project-specific SSID with the suffix ‘_mesh’ is used as the mesh ID. Forwarding via HWMP, which is used as standard with 802.11s, is deactivated.

### Access Point

The project-specific SSID is used as the SSID for this public WiFi. This is for clients to connect and use the services provided by the Kiezbox.

### Management AP

Each Kiezbox opens an access point for management. The global identifier with the suffix ‘_mgmt’ is used as the SSID. This AP is bridged directly into the management network. This AP is encrypted with a project-specific key using WPA2-PSK.

## Layer 2 network

### Layer 2 Mesh

B.A.T.M.A.N. is used as the mesh protocol on Layer 2. The VLAN functionality of batman is used to separate the individual districts from each other.

### VLANs

Each district has its own VLAN. The district ID is simply used as the VLAN ID.

***INFO:** Please note that VLAN IDs are usually specified as decimal numbers. The district IDs are specified in hexadecimal and must be converted. ( Example: 0x71 = 113 )*

## Layer 3 network

***INFO:** This section is currently under development and testing*

***INFO:** IPv6 will be handled similarly to the IPv4 setup and depends somewhat on the gateway logic, which is still being evaluated*

On layer 3, the babel routing protocol is used for routing between the individual districts and to the Internet.

IPv4: For the local network, the [private network](https://datatracker.ietf.org/doc/html/rfc1918) `10.0.0.0/8` subnet is used and subdivided into further logical segments. The individual districts each receive a `/16` for the subordinate neighbourhood boxes. A neighbourhood box then receives a `/24` for itself. The public client network is a separate `/16` and masqueraded before routing.

District subnets are subdivided according to district identifier. The district subnet is therefore `10.${district ID}.0.0/16`.

Kiezbox subnets are subdivided according to Kiezbox identifier. The Kiexbox subnet is therefore `10.${district ID}.${kiexbox UID}.0/24`.

An example from the Kiexbox project in Berlin. The Kiezbox with the ID ‘01’ in the Schöneberg district ‘71’ has the following subnet: `10.113.1.0/24` .

***INFO:** Please note that IPv4 addresses are specified as a sequence of four decimal numbers. The IDs of the Kiexboxes and districts are specified in hexadecimal and must be converted. ( Example: 0x71 = 113 )*

### Public network

A management network is used. This is distributed via VLAN 252 (district ‘fc’). So the network `10.252.0.0/16` is used on all boxes as client network.

### Management network

A management network is used. This is distributed via VLAN 254 (district ‘fe’). All boxes of a project that are connected to the mesh network can be reached in this network. The boxes can be reached via IPv4 at the following address `10.254.${district ID}.${kiezbox ID}`.

***INFO:** No DHCP server is operated on the management network. To reach the Kiexboxes, you must therefore manually assign an IPv4 in the `10.254.0.0/16` subnet to your device in the management network/AP. The `10.254.254.0/24` subnet is particularly suitable here, as this is not normally used.

Traffic from the management network is not routed to the Internet.

## LoRa Mesh

***INFO:** This section is currently under development and testing*

Meshtastic is used as LoRa-mesh implementation. Currently a separate encrypted Meshtastic channel is used for Kiezbox specific messages. It is planned to utilize the Public Key Cryptography currently being implemented in Meshtastic, as soon as it is stable enough.