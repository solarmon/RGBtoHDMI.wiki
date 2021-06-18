# RGBtoHDMI CPLD Quick Start Guide

Scan the following QR code to get a link to this page:

![](https://github.com/solarmon/RGBtoHDMI/blob/main/CPLD/RGBtoHDMI-CPLD-Quick-Start-Guide.png)

https://github.com/solarmon/RGBtoHDMI/wiki/RGBtoHDMI-CPLD-Quick-Start-Guide

# Requirements

* A Raspberry Pi Zero, one of:

  - Rasberry Pi Zero 1.3 (No Wireless, No Header)
  - Rasberry Pi Zero W (Wireless, No Header)
  - Rasberry Pi Zero WH (Wireless, Header)

**Note:** The solution doesn't use/need wireless, but getting the WH version may be the easiest and most convenient. If there is no header, you will have to source and solder it on yourself.

* Micro SD card
  - for use in the Raspberry Pi for the firmware and for storing screenshots.
  - The RGBtoHDMI Raspberry Pi software takes up less than 50MB of space, so most micro SD card storage sizes will be suitable.

* Mini HDMI adapter/cable
  - The Raspberry Pi Zero has a mini HDMI connector, and this needs to be presented to the outside of the Amiga case.

# Preparing the Raspberry Pi Firmware

* Download the latest Raspberry Pi firmware from:

https://github.com/hoglet67/RGBtoHDMI/releases

* Unzip the file and copy the whole contents of it to the root of the micro SD card.

# Single Button Mode:

If you are using only single menu button (BT1) you need to enable single button mode for these CPLD based RGBtoHDMI boards. Otherwise, the default for CPLD boards is three button mode.

The rest of the guide is based on **Single Button Mode**.

* Edit the following file on the micro SD card:

`Profiles/Default.txt`

set the 'single_button_mode' option to 1: 

`single_button_mode=1`

Don't forget to **save** the file!

Note: In single button mode (BT1) the the following actions are:

 - With no OSD menu showing, a **short** button press to takes a screen capture.
 - With no OSD menu showing, a **long** button press displays the OSD menu.
 - Whilst in the OSD menu, a **short** button press moves down the menu item.
 - Whilst in the OSD menu, a **long** to 'select' the currently highlighted menu item.

# CPLD Recovery Menu:

**This step is required only if the CPLD chip has not already been programmed.**

Note: Sometimes the recovery menu does not appear (screen is blank) you need to reboot again until it does appear.

• You should see the CPLD Recovery screen.
* Use **short** button presses to highlight '`6-12_BIT_RGB_CPLD`'
* **Long** button press to select '`6-12_BIT_RGB_CPLD`'.
* **Long** button select again to confirm

It should cycle through these different actions:
- 'Erasing'
- 'Programming'
- 'Verifying'
- 'Reboot'

Once the CPLD chip is programmed, you can now perform the initial setup and configuration.

# Profile selection:

By default, the RGBtoHDMI does not have the right profile for use in an Amiga. You need to make sure the **amiga** profile is used.

* In OSD menu, *short** button press to got to **Profile**.
- **Long** button press to  select **Profile**. 
- **Short** button press until it changes to '**Amiga**'. (Default is '**Acorn Electron**', so it should be the next one).
- **Long** button press to go back up the OSD menu.


# Auto Calibrate:

Even when the correct **Amiga** profile is used, it is may not be calibrated for your Amiga. An auto calibration is required.

 - In OSD menu, use **short** button presses until you get to "**Auto Calibrate Video Settings**" 
 - **Long** button press to select it.
 - **Long** button press again to confirm.

# Save configuration:

Make sure the changes have been saved to your Raspberry Pi.

- In OSD menu, Use **short** button presses until you get tpo "**Save Configuration**"
* **Long** button press to select "**Save Configuration**"
* **Short** button press to get to 'Return' and long press to exit the OSD menu.