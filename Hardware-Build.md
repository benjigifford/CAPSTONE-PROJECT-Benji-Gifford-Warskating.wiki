This article is a tutorial for the hardware construction of the THRESHER device, plus how to get the OS up and running.

![image](https://github.com/LilPest0/CAPSTONE-PROJECT-Benji-Gifford-Warskating/assets/90120192/be7f2892-f9dc-4886-8aa3-76e862d95fc4)

We will go over:
- Imaging Raspberry Pi OS to a MicroSD card
- Setting proper configs for the monitor
- Hardware assembly

***

## Gathering Parts

Here's a list of parts I used for this project, with links for purchase.

- [Raspberry Pi 3B](https://r.search.yahoo.com/_ylt=AwrEb96YVCFmygQAWvJXNyoA;_ylu=Y29sbwNiZjEEcG9zAzEEdnRpZAMEc2VjA3Ny/RV=2/RE=1714669976/RO=10/RU=https%3a%2f%2fwww.raspberrypi.com%2fproducts%2fraspberry-pi-3-model-b-plus%2f/RK=2/RS=ISOuqkW2fViShfaXnY0dinrgFO0-)
- [ElecLab 7.4” LCD Touchscreen (1200x400)](https://www.amazon.com/ElecLab-Raspberry-Touchscreen-Capacitive-1280x400/dp/B09YJ37SBH/ref=asc_df_B09YJ37SBH?tag=bingshoppinga-20&linkCode=df0&hvadid=79920882151984&hvnetw=o&hvqmt=e&hvbmt=be&hvdev=c&hvlocint=&hvlocphy=&hvtargid=pla-4583520401452720&psc=1)
- [NEO-6M Ublox GPS Dongle](https://www.amazon.com/DWEII-GY-NEO6MV2-NEO6MV2-Control-Antenna/dp/B0BBM3MSJV/ref=sr_1_4?adgrpid=1339207551355912&dib=eyJ2IjoiMSJ9.wZ9gyz2L9D77FNNCoCeKRAEaV2UkCqYZ9M-2b9h3NwS9RJEkNvvoJzjCh_7kIrgYQ2ogYMaJlrxVare_PYrKVpOT6JCkFQ0OOy8k5tZgXnT5V_FkSR3jnrAxUqZti7iOORVrCuw8OBSBcIzOz2Nzuz2qyZ1WMqOGpWrdWBppvWFumMNEZGV69jLf8VLWywbzRvngw-S2pymVghumPD-yQXFUCqfIAB1j6CMrZLt1wvku93Fy3NMtiZL-68te1PgPl7j6-0MtPcIRKc_2mbOuceSD1m7d4wTBasSDi0Mv2aM.kyd9KJN3exivSenc4y3SnFfARv_ISAQbNxP9CnmO5OU&dib_tag=se&hvadid=83700733176603&hvbmt=be&hvdev=c&hvlocphy=67379&hvnetw=o&hvqmt=e&hvtargid=kwd-83701512285749%3Aloc-190&hydadcr=18826_13353392&keywords=neo%2Bgps%2B6m&qid=1713460513&sr=8-4&th=1)
- [Panda Wireless PAU09 Antenna](https://www.amazon.com/Panda-Wireless%C2%AE-Wireless-Adapter-Antennas/dp/B0B2QD6RPX/ref=sr_1_5?dib=eyJ2IjoiMSJ9.WvNj-tO6TZzQ54gCyYRYXSP0L414Gg1Z6Nr9FDkRWbaS0PnnJj3qzTXKxMRTx-5V_TCL8395j4Yltcve6UnONvdxLUdN61YjfPyFk3KK8SeCMDE2L5JMMtCUseNnxKFtCRNnjEXcNujVTX3zXzIuAJ5OfxHumxsjS4Y-IbYkITM.CK4ZsgAA8ZcZAyAUPRvb_k9qCeH2aMCekuzTRzqr0YY&dib_tag=se&m=A1K5RDMQ6V4659&marketplaceID=ATVPDKIKX0DER&qid=1713460599&redirect=true%3Ftag%3Dpandaw-20&s=merchant-items&sr=1-5)
- [Mini Bluetooth Keyboard](https://www.amazon.com/iPazzPort-Wireless-Handheld-Raspberry-KP-810-19S/dp/B01CE70TZC/ref=sr_1_6?crid=2AVZN33IVABOS&dib=eyJ2IjoiMSJ9.MXMLAOqlypZVDlg6RTgsG5gQbLNSRsC6xuDqP6dBOceIwZ3Zu8oPSTXKjbHQskWjcBfcalbX-NB-R81H0uBhQlLHxX9dHtbiQSMuU_xHracr8ABMxdEhtkPpUUi_5pdcimTEWqxEbwsdmQLMZZnj5IzTyGipUFF4gjr0xDRdEac47jbwyQHbOhtSSKUQXXKn31P0PpjPMcoyv4UnJl2hnaHVjrJr-XcroV8laTGv394.zajlGV63WaQp9LoYtY9N-s06EbzYTaatNeENEW6n7CQ&dib_tag=se&keywords=small+bluetooth+keyboard+for+raspberry+pi&qid=1713460672&sprefix=small+bluetooth+keyboard+for+raspberry+pi%2Caps%2C76&sr=8-6)
- [Battery Pack](https://verygoodelectronics.com/product/raspberry-pi-battery-pack/)
- 64 GB MicroSD Card

## Raspberry Pi OS Imaging

I was considering running Parrot Security OS or Kali for this project, but I decided against those because I wanted to avoid driver issues with the hardware I'm using. If this wasn't critical to my academic career, then I would have experimented with another OS, but I just went with Raspbian to be safe.

On your computer, download the Raspberry Pi Imager from the [Raspberry Pi website.](https://www.raspberrypi.com/software/)

![image](https://github.com/LilPest0/CAPSTONE-PROJECT-Benji-Gifford-Warskating/assets/90120192/ea5f1737-7cce-46e5-ad8a-36d6ec529096)

Plug in your MicroSD card. Open Raspberry Pi Imager

- I went with these parameters:

![image](https://github.com/LilPest0/CAPSTONE-PROJECT-Benji-Gifford-Warskating/assets/90120192/9dfa8212-9889-48ba-9b27-984b44b646db)

Make sure to choose your SD card as the storage. Go through with the imaging.

### Setting correct display settings

Before installing the monitor, you're gonna need to edit the `config.txt` file on the Pi to prevent overscan or big black bars obscuring your screen. This is how I did it:

- Plug in the SD card to your computer again
- In the files, find `config.txt`
- Edit the file as so:

[config.txt](https://github.com/LilPest0/CAPSTONE-PROJECT-Benji-Gifford-Warskating/blob/main/config.txt)
```
# This is the config settings I set to get the monitor to work on my Raspberry Pi.
# Monitor used: https://www.amazon.com/ElecLab-Raspberry-Touchscreen-Capacitive-1280x400/dp/B09YJ37SBH 

# For more options and information see
# http://rpf.io/configtxt
# Some settings may impact device functionality. See link above for details

# uncomment if you get no picture on HDMI for a default "safe" mode
#hdmi_safe=1

# uncomment the following to adjust overscan. Use positive numbers if console
# goes off screen, and negative if there is too much border
overscan_left=-300
overscan_right=0
overscan_top=0
overscan_bottom=-10

# uncomment to force a console size. By default it will be display's size minus
# overscan.
#framebuffer_width=1280
#framebuffer_height=700
framebuffer_width=1280
framebuffer_height=400

# uncomment if hdmi display is not detected and composite is being output
#hdmi_force_hotplug=1

# uncomment to force a specific HDMI mode (this will force VGA)
#hdmi_group=1
#hdmi_mode=1

# uncomment to force a HDMI mode rather than DVI. This can make audio work in
# DMT (computer monitor) modes
#hdmi_drive=2

# uncomment to increase signal to HDMI, if you have interference, blanking, or
# no display
#config_hdmi_boost=4

# uncomment for composite PAL
#sdtv_mode=2

#uncomment to overclock the arm. 700 MHz is the default.
#arm_freq=800

# Uncomment some or all of these to enable the optional hardware interfaces
#dtparam=i2c_arm=on
#dtparam=i2s=on
#dtparam=spi=on

# Uncomment this to enable infrared communication.
#dtoverlay=gpio-ir,gpio_pin=17
#dtoverlay=gpio-ir-tx,gpio_pin=18

# Additional overlays and parameters are documented /boot/overlays/README

# Enable audio (loads snd_bcm2835)
dtparam=audio=on

# Automatically load overlays for detected cameras
camera_auto_detect=1

# Automatically load overlays for detected DSI displays
display_auto_detect=1

# Enable DRM VC4 V3D driver
#dtoverlay=vc4-kms-v3d
max_framebuffers=2

# Run in 64-bit mode
arm_64bit=1

# Disable compensation for displays with overscan
#disable_overscan=1

[cm4]
# Enable host mode on the 2711 built-in XHCI USB controller.
# This line should be removed if the legacy DWC2 controller is required
# (e.g. for USB device mode) or if USB support is not required.
otg_mode=1

[all]

[pi4]
# Run as fast as firmware / board allows
arm_boost=1

[all]
hdmi_force_hotplug=1
hdmi_group=2
hdmi_mode=87
hdmi_ignore_edid=0xa5000080
hdmi_timings=1280 0 64 2 18 400 0 10 3 42 0 0 0 60 0 37330000 3
hdmi_drive=1
```

Save and close the file. Insert the SD card in the Pi.

## Hardware Assembly

The monitor comes with a connector for the Pi, and it uses AUX, USB-C & MicroHDMI. Simply plug it in, screw the two together and you have your basic computer!

![image](https://github.com/LilPest0/CAPSTONE-PROJECT-Benji-Gifford-Warskating/assets/90120192/f887b78e-9f11-4f2d-bdec-7c5807f122f1)

![image](https://github.com/LilPest0/CAPSTONE-PROJECT-Benji-Gifford-Warskating/assets/90120192/a9a38d98-71be-41e5-8275-e741e24f6232)

The case is 3D printed, and the STL can be sourced [here.](https://github.com/eleclab-rpi/7INCH4_HDMI_1280x400/blob/main/7inch4_1280x400_Case_Type3B_For_RPI.STL)

The rest of the components all connect via USB, so its basically just plug & play.

I taped the battery to the back to make the device a bit more ergonomic.

![image](https://github.com/LilPest0/CAPSTONE-PROJECT-Benji-Gifford-Warskating/assets/90120192/44965656-0ff1-498d-b68a-06af7be9e0f1)

And that's it! See how to get the software up and running in the next [guide.](https://github.com/LilPest0/CAPSTONE-PROJECT-Benji-Gifford-Warskating/wiki/Wardriving-on-a-Raspberry-Pi:-Software-Installation-(Kismet,-GPSD-and-Aircrack))