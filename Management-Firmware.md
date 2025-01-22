# Firmware Installation and Setup

The Firmware for the Kiezbox management controller is based on [Meshtastic](https://meshtastic.org/) and the functionality is implemented mostly as [custom meshtastic module](https://meshtastic.org/docs/development/device/module-api/).

## Prerequisites

Meshtastic uses [platformio](https://platformio.org/) as base for it's build system. Platformio is [available as CLI (Core)](https://docs.platformio.org/en/latest/core/installation/index.html) and also as IDE [integrated into VSCode](https://docs.platformio.org/en/latest/integration/ide/pioide.html#platformio-for-vscode)

### Installing platformio CLI/Core

This installs platformio in a [python virtual environment](https://docs.python.org/3/library/venv.html).

```
$ python3 -m venv venv-platformio
$ source venv-platformio/bin/activate
$ pip install --upgrade platformio
```

## Firmware build

### Setup

```
$ git clone https://github.com/technologiestiftung/kiezbox-meshtastic-firmware.git`
$ cd kiezbox-meshtastic-firmware
# optionally if you intend to view or edit the protobuf definitions
$ git submodule update --init
```

| :memo: | Also refer to the [meshtastic build instructions](https://meshtastic.org/docs/development/firmware/build/) if needed |
|-|:-|

### Building

This builds all needed files and also fetches and builds any dependencies defined in platformio.

```
$ pio run
```

or hit the **build** [button in the IDE](https://docs.platformio.org/en/latest/integration/ide/vscode.html#platformio-toolbar)

| :memo: | don't forget to activate venv-platformio before |
|-|:-|

### Flashing the device

```
$ pio run -t upload --upload-port /dev/ttyUSB0
```

or hit the **upload** [button in the IDE](https://docs.platformio.org/en/latest/integration/ide/vscode.html#platformio-toolbar)

| :memo: | the `--upload-port` may vary depending on your system. Make sure your user has access to serial devices |
|-|:-|

| :memo: | platformio also has [short reference for the CLI](https://docs.platformio.org/en/latest/core/quickstart.html#process-project) and a [list of tutorials](https://docs.platformio.org/en/latest/tutorials/index.html) |
|-|:-|

## Device configuration

After building and flashing the meshtastic firmware some configuration is required to the device and the kiezbox module config.

### Preperation

The configuration can be done with the meshtastic python client.

#### Building the python client

```
$ python3 -m venv venv-meshtastic
$ source venv-meshtastic/bin/activate
$ git clone https://github.com/technologiestiftung/kiezbox-meshtastic-python.git
$ cd kiezbox-meshtastic-python
# optionally if you intend to view or edit the protobuf definitions
$ git submodule update --init
# For the build poetry is needed
$ pip install poetry
# building and installing the meshtastic client (into the virtual environment)
$ poetry build && poetry install
```

To see if the meshtatsic client and you device works, you can e.g. export the config.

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

### Device configuration

There is some configuration needed to make the device and the kiezbox module work.

#### General configuration

```
# Setting the LoRa region to Europe on 868 MHz
$ meshtastic --port /dev/ttyUSB0 --set lora.region EU_868
# Optionally disable bluetooth if not needed
$ meshtastic --port /dev/ttyUSB0 --set bluetooth.enabled false
```
| :memo: | the `--port` may vary depending on your system. Make sure your user has access to serial devices |
|-|:-|

#### Kiezbox specific

```
# Adding the kiezbox channel
$ meshtastic --port /dev/ttyUSB0 --ch-add kiezbox
# this generates a psk for the kiezbox channel, which can be obtained with `meshtastic --port /dev/ttyUSB0 --info`
# On all other devices use the same psk
# meshtastic --port /dev/ttyUSB0 --ch-set psk 0xPSK_FROM_BEFORE_BUT_IN_HEX_WHY? --ch-index 1
```

dev_type is defined [here](https://github.com/technologiestiftung/kiezbox-meshtastic-protobufs/blob/ec3cca0d64efe201cd69a1fe1dec3e3a05e70647/meshtastic/kiezbox_control.proto#L35). `0` is the default for the kiezbox core management module.

```
# Setting the device type and the IDs
$ meshtastic --port /dev/ttyUSB0 --set kiezbox_control.dev_type 0
$ meshtastic --port /dev/ttyUSB0 --set kiezbox_control.box_id XXX
$ meshtastic --port /dev/ttyUSB0 --set kiezbox_control.dist_id YYY
$ meshtastic --port /dev/ttyUSB0 --set kiezbox_control.sens_id ZZZ
```

You can use the python client to listen to and print messages and also show debugging logs:

```
$ meshtastic --port /dev/ttyUSB0 --seriallog --listen
```

Enable kiezbox module when you have the hardware setup ready

```
$ meshtastic --port /dev/ttyUSB0 --set kiezbox_control.enabled true
```

The device should respond now and depending on the device type should send periodic sensor data.

| :memo: | don't forget to activate venv-meshtastic to use the python client |
|-|:-|