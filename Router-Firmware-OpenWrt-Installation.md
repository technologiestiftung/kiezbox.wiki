# OpenWrt Installation

## Manual OpenWrt Installation

### 0. Build the OpenWrt image (+ imagebuilder)

- should already be done
- will later be be automated with the Github actions

### 1. Download the imagebuilder

1. Download 'openwrt-imagebuilder-XXXXXXXXXXXXX-mediatek-filogic.Linux-x86_64.tar.xz' from [kiezbox.ds-apps.tsb-berlin.de](https://kiezbox.ds-apps.tsb-berlin.de/releases/23.05.3/targets/mediatek/filogic/)
2. unpack the imagebuilder

```
$ tar -J -x -f openwrt-imagebuilder-XXXXXXXXXXXXX-mediatek-filogic.Linux-x86_64.tar.xz
```

### 1.1 Install imagebuilder prerequisites

#### 1.1.A On Linux

- For Debian: `sudo apt install build-essential libncurses-dev zlib1g-dev gawk git gettext libssl-dev xsltproc rsync wget unzip python3 python3-distutils`
- For other distros and updated instructions refer to the [OpenWrt Wiki](https://openwrt.org/docs/guide-developer/toolchain/install-buildsystem#linux_gnu-linux_distributions)

#### 1.1.B On Windows/WSL

Follow the WSL Guide in the [OpenWrt Wiki](https://openwrt.org/docs/guide-developer/toolchain/wsl)

### 2. Create the config

> [!CAUTION]
> Kiezbox project files should be kept private, as they may contain secrets/keys

#### 2.A Create the config for your kiezbox project

Use and/or copy the template config from the main repository

```
$ cp -r files_template files
```

#### 2.B Clone an existing config 

> [!WARNING]
> This just serves as an example as this repo is private

```
$ git clone https://github.com/technologiestiftung/kiezbox-openwrt-files.git files
```

### 3. Build the image

```
$ cd openwrt-imagebuilder-XXXXXXXXXXXXX-mediatek-filogic.Linux-x86_64

$ make image PROFILE="bananapi_bpi-r3" PACKAGES="wpad-mbedtls -wpad-basic-mbedtls kb-base-conf kb-extra-debug kb-extra-app-deps kb-keyring-dev" FILES="../files" ROOTFS_PARTSIZE="30000"
```

### 4. Flash image to the device

#### 4.1 Flash to SD Card

The Image file is located at `./bin/targets/mediatek/filogic/openwrt-XXXXXXXXXXXXX-mediatek-filogic-bananapi_bpi-r3-sdcard.img.gz`

##### 4.1.A Windows

- use this https://sourceforge.net/projects/win32diskimager/
- or this ? https://www.hifiberry.com/docs/software/how-to-write-an-image-file-onto-a-sd-card/
- the balena etcher seems to not work, as it detects the wrong image format from the file  ...

##### 4.2.B Linux / ( WSL ? )

```
$ gunzip -c openwrt-XXXXXXXXXXXXXX-mediatek-filogic-bananapi_bpi-r3-sdcard.img.gz | dd bs=4M of=/dev/DEVICES status=progress
```

### 5 Accessing the device

- insert SDcard
- power on

#### 5.1 Install/Switch from SDCARD to NAND Storage (optional)

> TODO: Add instructions

#### 5.1 Join the device management Network

- join WiFi named something like 'kb-a-fd-XX_mgmt'
    - where XX is randomly auto-assigned
    - the password is defined in you config file from step 2.
- assign yourself an IP in subnet `10.254.0.0/16`
- ssh onto the device
    - `ssh root@10.254.253.XX`, where XX is the value from above converted from hex to decimal
    - password is in you config file from step 2.

### 6. Determine device ID

#### 6.A Currently the MAC address of `eth0` is used as device ID

```
cat /sys/class/net/eth0/address | tr -d :
```

### 7. Update config

- copy the ID from step 6.
- put the ID as new device into the config file (./etc/config/kboxes) from step 2. and assign correct disctrict and device ID

### 8. rebuild image

- repeat step 3
- the image should now include the configuration for the new device

### 9. flash firmware update

- connect to routers web interface on `https://10.254.253.XX:8443`, where XX is the value from above converted from hex to decimal
- goto 'System' > 'Backup/Flash Firmware' and select 'Flash Image ...'
    - upload sysupgrade file from `bin/targets/mediatek/filogic/openwrt-XXXXXXXXXX-mediatek-filogic-bananapi_bpi-r3-squashfs-sysupgrade.itb`
    - **UNCHECK** 'Keep settings and retain the current configuration'
    - then update
- device will reboot and is now configured

### 10. manually install message app

Currently the emergency message app is being reworked.
You could manually install it and 

> TODO: Update/Add instructions

### 11. Try it out

- join the WiFi named kiez.box (or however you configured it in Step 2.)
- the captive Portal should redirect you to the test page or if you completed Step 11. to the emergency message app