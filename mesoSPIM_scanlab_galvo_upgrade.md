# Upgrading a mesoSPIM V4/V5 to Scanlab scanners

## Background
Several exisiting mesoSPIM V4/V5 were upgraded with Scanlab Dynaxis 14/1 scanners in 2019. This document provides an overview of the necessary modification steps.

Using larger scanners has the following advantages:
* with 14 mmm scanners, a higher excitation NA (0.15) can be achieved. Compared to the NA 0.1 beam provided by Thorlabs 10 mm, both the axial resolution and
shadow reduction are improved
* the galvos can be run at 200 and 400 Hz

However, there are several challenges as well:
* while testing early versions of the Scanlab galvos with the mesoSPIM, we had problems with overheating of the galvo power supplies (Thorlabs GVS011), Scanlab driver boards and scanners themselves. We therefore added fans to all components


## Important notes
:warning: The serial numbers of scanners and driver Use a Scanlab scanner only in combination
:warning: **TODO** The maximum voltage has to be set to...
:warning: **TODO** Update the configuration file, this and this commit...


## Component overview
### Custom driver box & fan-cooled galvo mount
![Modified GPS011](images\galvo_scanners\scanlab\scanlab-driver-and-scanner-mounted.jpg)

### Modified Thorlabs GPS011 with custom fan
![Modified GPS011](images\galvo_scanners\scanlab\GPS011_with_custom_fan.jpg)

## Necessary parts for the upgrade
* 2x sets of:
  - Scanlab galvo mounts (left & right)
  - Scanlab scanners
  - Custom scanner drivers
  - modified Thorlabs power supplies
* 2x Thorlabs 50 mm 12.7 mm posts
* [[Alignment tools to realign an excitation path|general_alignment]]
  - Shear plate
  - alignment collimator
  - Position indicator
  - Adjustable arm

## Alignment: Overview and rationale
The Scanlab mirror mounts are larger than the Thorlabs scanner mounts. This means that

## Handling of scanners & mounts
:warning: The
:warning: Be extra careful when installing and removing the galvo scanners from the mount to avoid scratching the mirrors.

![Scanner mount and position indicator](images/scanlab_galvo_upgrade/IMG_20190718_092842_scaled.jpg)

## Step-by-step guide

### Remove old scanner mounts and clear
* remove the old (Thorlabs or other manufacturer) scanner & scanners
* remove the linear stage & its baseplate
* remove the rail carrying the relay lenses
* remove the inner 50 mm post

### Install new scanner mounts and scanners
After clearing the excitation breadboard place the galvo mount according to the picture. Use two screws to fasten the scanner mount to the raised breadboard. Gently tighten one of the screws and leave the other untightened. The tighter screw will be used as a pivot point to
Place a
Use a position indicator to make the galvo mount parallel to the
detection axis. Indicate against the front surface of the galvo mount and make
sure that the movable indicator does not drop into the holes for 60 mm cage rods which will later be used to mount the scan lens.

![Scanner mount and position indicator](images/scanlab_galvo_upgrade/IMG_20190718_095727_scaled.jpg)

Slide the indicator back and forth to measure the position difference along
the front surface. Gently tap the scanner mount. A position delta of <30 microns is usually sufficent. In this example, the delta is <5 micron.

![Scanner mount and position indicator](images/scanlab_galvo_upgrade/IMG_20190718_095732_scaled.jpg)

Place the baseplate for the linear stage according to the picture.
![](images/scanlab_galvo_upgrade/IMG_20190718_100611_scaled.jpg)

Modify the
TODO: Explain reason for the washer
![](images/scanlab_galvo_upgrade/IMG_20190718_100734_scaled_annotated.jpg)

![Add 50 mm post](images/scanlab_galvo_upgrade/IMG_20190718_100745_scaled.jpg)

Add two 1.5 inch spacers with 5 mm thickness to each post.
![Adding 1.5 inch 5 mm spacers](images/scanlab_galvo_upgrade/IMG_20190718_100718_scaled.jpg)

Mount the FLS40 rail on top. Use a flat part to make the rail parallel the galvo mount before tightening the screws.
![Add FLS40 rail](images/scanlab_galvo_upgrade/IMG_20190718_100940_scaled.jpg)

The post was replaced and shifted to allow the hot air from the galvo fan to
clear the posts carrying the rail.
![Clear airflow](images/scanlab_galvo_upgrade/IMG_20190718_103258_scaled.jpg)

Mount the linear stage on the baseplate an add the
![Adding the fold mirror mount](images/scanlab_galvo_upgrade/IMG_20190718_114501_scaled.jpg)

Use a water level to
![Adding the fold mirror mount](images/scanlab_galvo_upgrade/IMG_20190718_112733_scaled.jpg)

## Excitation path alignment
Photos for reference only...
