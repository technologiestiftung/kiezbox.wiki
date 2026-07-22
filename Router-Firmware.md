# OpenWrt Installation

## Manual OpenWrt Installation

### 0. Build the OpenWrt image (+ imagebuilder)

- should already be done
- will later be be automated with the Github actions

### 1. Download the imagebuilder

1. Download 'openwrt-imagebuilder-XXXXXXXXXXXXX-mediatek-filogic.Linux-x86_64.tar.xz' from [the firmware archive](https://kiezbox.ts.berlin/releases/23.05/targets/mediatek/filogic/)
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

> [!CAUTION]
> OpenWRT imagebuilder [on WSL is not officially supported](https://openwrt.org/docs/guide-user/additional-software/imagebuilder#wsl)

### 2. Create the config

> [!CAUTION]
> Kiezbox project files should be kept private, as they may contain secrets/keys

#### 2.1 Create the config for your kiezbox project

Copy the template config from [the template repository](https://github.com/technologiestiftung/kiezbox-openwrt-files-template)

```
$ git clone https://github.com/technologiestiftung/kiezbox-openwrt-files-template.git files
```

#### 2.2 Adapt the configuration

These are the most important files to adapt:
```
overlay/etc/config/kbproj
overlay/etc/config/kboxes
overlay/etc/config/kbdist
overlay/etc/dropbear/authorized_keys
overlay/etc/lighttpd
overlay/root/.env
```

> TODO: some of these files should be moved or consolidated. (e.g. root/.env)

### 3. Build the image

```
$ cd openwrt-imagebuilder-XXXXXXXXXXXXX-mediatek-filogic.Linux-x86_64

$ make image PROFILE="bananapi_bpi-r3" PACKAGES="wpad-openssl -wpad-basic-mbedtls kb-base-conf kb-extra-debug kb-keyring-dev kb-extra-phone kb-extra-storage kb-gateway-service kb-extra-app" FILES="../files" ROOTFS_PARTSIZE="30000"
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
- make sure the [boot devices selection jumpers](https://docs.banana-pi.org/en/BPI-R3/BananaPi_BPI-R3#_jumper_setting) are corretly set to boot from SDCard
- power on

#### 5.1 Install/Switch from SDCARD to NAND Storage (optional)

> TODO: Add instructions

#### 5.2 Join the device management Network

- join WiFi named something like 'kb-a-fd-XX_mgmt'
    - where XX is randomly auto-assigned
    - the password is defined in you config file from step 2.
- assign yourself an IP in subnet `10.254.0.0/16`
- ssh onto the device
    - `ssh root@10.254.253.XX`, where XX is the value from above converted from hex to decimal
    - password is in you config file from step 2.

The device can also be accessed locally over the lan/wan interface.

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

> [!NOTE]
> This seems unnecessary, but is currently sadly necessary, as the MAC address of the bananpi r3 is generated on first boot by the bootloader and can thus can also be used as identifier after first boot. The bananapi r3 also does not seem to have a accessible serial number.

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