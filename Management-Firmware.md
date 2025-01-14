# Firmware Installation and Setup

The Firmware for the Kiezbox management controller is based on Meshtastic and implemented mostly as custom meshtastic module.

## Prerequisites

The meshtastic buildsystem is based on platformio.

### Installing platformio

```
python3 -m venv venv-platformio
source venv-platformio/bin/activate
pip install --upgrade platformio
```

Note: other installation methods > https://docs.platformio.org/en/latest/core/installation/index.html

Note: platformio also has a gui/IDE > https://docs.platformio.org/en/latest/integration/ide/pioide.html

## Firmware build

### Setup

```
git clone https://github.com/technologiestiftung/kiezbox-meshtastic-firmware.git`
# don't forget to activate venv-platformio
cd kiezbox-meshtastic-firmware
# optionally if you like to see/edit the protobufs
# git submodule update --init
```

Note: the official meshtastic firmware docs > https://meshtastic.org/docs/development/firmware/build/

### Building

```
pio run
```

### Flashing the device

```
pio run -t upload --upload-port /dev/ttyUSB0
```

Note: the upload port may vary depending on your system. Make sure your user has access to serial devices.

Note: instructions for windows may differ

Note: official platformio documentation > https://docs.platformio.org/en/latest/core/quickstart.html#process-project

## Device configuration

### Preperation

The configuration is done with the meshtastic python client, which has to be build first.

```
python3 -m venv venv-meshtastic
source venv-meshtastic/bin/activate
git clone https://github.com/technologiestiftung/kiezbox-meshtastic-python.git
cd kiezbox-meshtastic-python
# optionally if you like to see/edit the protobufs
# git submodule update --init
pip install poetry
poetry build && poetry install
```

test if it works:
```
$ meshtastic --port /dev/ttyUSB0 --export-config
# start of Meshtastic configure yaml
channel_url: https://meshtastic.org/e/#XXXXXX
config:
  bluetooth:
    enabled: true
    fixedPin: 123456
    mode: FIXED_PIN
  device:
    nodeInfoBroadcastSecs: 10800
  display:
    screenOnSecs: 600
  lora:
    hopLimit: 3
    sx126xRxBoostedGain: true
    txEnabled: true
    txPower: 30
    usePreset: true
...
module_config:
  ambientLighting:
    blue: 44
    current: 10
    green: 205
    red: 90
...
owner: Meshtastic dead
owner_short: dead

```

### General configuration

There is some configuration needed to make the Kiezbox module work.

```
meshtastic --port /dev/ttyUSB0 --set lora.region EU_868
meshtastic --port /dev/ttyUSB0 --ch-add kiezbox
# this generates a psk for the kiezbox channel, which can be obtained with `meshtastic --port /dev/ttyUSB0 --info`
# On all other devices use the same psk
# meshtastic --port /dev/ttyUSB0 --ch-set psk 0xPSK_FROM_BEFORE_BUT_IN_HEX_WHY? --ch-index 1
meshtastic --port /dev/ttyUSB0 --set bluetooth.enabled false
meshtastic --port /dev/ttyUSB0 --set bluetooth.mode RANDOM_PIN
```


### Kiezbox specific

dev_type is defined [here](https://github.com/technologiestiftung/kiezbox-meshtastic-protobufs/blob/kiezbox-v2.5.0/meshtastic/kiezbox_control.proto). `0` is the default for the kiezbox core management module.

```
meshtastic --port /dev/ttyUSB0 --set kiezbox_control.dev_type 0
meshtastic --port /dev/ttyUSB0 --set kiezbox_control.box_id XXX
meshtastic --port /dev/ttyUSB0 --set kiezbox_control.dist_id YYY
meshtastic --port /dev/ttyUSB0 --set kiezbox_control.sens_id ZZZ
```

Listen to mesh messages and show debugging logs
```
meshtastic --port /dev/ttyUSB0 --seriallog --listen
```

Enable kiezbox module when you have the hardware setup ready
```
meshtastic --port /dev/ttyUSB0 --set kiezbox_control.enabled true
```

The device should respond now and send periodic sensor data.
