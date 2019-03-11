# Setting up the sample XYZ stages

## Overview
![XYZ Stages](images/cad/v4/setup/mesoSPIM-V4-sample-stages-1600.jpg)

**Overview of the mesoSPIM V4 sample stages:** The travel range of the V4
sample stages is currently 44.5 mm × 100 mm × 44.5 mm (X/Y/Z). The stages
are produced by Physik Instrumente, Germany: M-112K033 (for X & Z movement),
L-406.40DG10 (Y movement), M-116.DG (sample rotation) and controlled
by a C-884 controller. The sample XYZ &
rotation stages are mounted on a massive aluminum block (150×65×300 mm3)
that has a central hole for the detection objective (termed the ‘bird house’).
A drawing of the bird house can be found [here](https://github.com/mesoSPIM/mesoSPIM-hardware-documentation/blob/master/mesoSPIM_V4/drawings/Sample-Stage-Gate-Safety-Volume.pdf)

## Step-by-step guide

### Attach a X95 carrier/corner connector to the bottom of the bird house

### Mount the bird house on a FLS95 rail

### Mount the large mounting bracket on the bird house

![XYZ Stages](images/xyz_stages/IMG_7615_scaled.jpg)

Add pins for the L-406 Linear Stage to the mounting bracket:

![XYZ Stages](images/xyz_stages/P_20180425_173731_scaled.jpg)
![XYZ Stages](images/xyz_stages/IMG_7620_cropped_scaled.jpg)

### Mount the L-406 stage
![XYZ Stages](images/xyz_stages/P_20180425_174027_scaled.jpg)
![XYZ Stages](images/xyz_stages/IMG_7621_scaled.jpg)
![XYZ Stages](images/xyz_stages/IMG_7623_scaled.jpg)

Add pins for the smaller mounting bracket:

![XYZ Stages](images/xyz_stages/IMG_7627_cropped_scaled.jpg)

Mount the bracket -- this might require some nudging & force:

![XYZ Stages](images/xyz_stages/P_20180425_174305_scaled.jpg)
![XYZ Stages](images/xyz_stages/IMG_7631_cropped_scaled.jpg)

### Mount the X & Z stages
The X & Z stages are M-112K033 stages with 44.5 mm travel range.
The stage position can be moved manually by inserting a hex key into the stages:

![XYZ Stages](images/xyz_stages/IMG_7636_cropped_scaled.jpg)
![XYZ Stages](images/xyz_stages/IMG_7640_cropped_scaled.jpg)

Attach the stages as follows:

![XYZ Stages](images/xyz_stages/IMG_7648_cropped_scaled.jpg)
![XYZ Stages](images/xyz_stages/IMG_7652_cropped_scaled.jpg)

Mount the adapter plate to the M-116 rotation stage:

![XYZ Stages](images/xyz_stages/IMG_7656_cropped_scaled.jpg)

### Mount the M-116 adapter to the M-116 stage and attach it to the Z-Stage (M-112K033)
Use 3x M2.5 6 mm cap screws.

![XYZ Stages](images/xyz_stages/IMG_7659_cropped_scaled.jpg)


![XYZ Stages](images/xyz_stages/IMG_7410_scaled.jpg)

![XYZ Stages](images/xyz_stages/IMG_7684_cropped_scaled.jpg)

### Attach the magnetic sample holder
![XYZ Stages](images/xyz_stages/IMG_7411_cropped_scaled.jpg)

### Attach the cables to the birdhouse
![XYZ Stages](images/xyz_stages/IMG_7332_cropped_scaled.jpg)

Additional strain relief might be useful:

![XYZ Stages](images/xyz_stages/IMG_7603_cropped_scaled.jpg)

### Wire the stages to the controller
![XYZ Stages](images/xyz_stages/IMG_7706_scaled.jpg)

Cable assignment to channels is as follows:
* 1st axis: M-112K033 ("X")
* 2nd Axis: L-406.40DG10 ("Y")
* 3rd axis: M-112K033 ("Z")
* 4th axis: M-116.DG ("Rotation")
* 5th axis: M-406.4PD ("Focus")

**The 5th axis ("Focus") is set up as part of the detection system**.
In case the detection system is not set up yet, you can test & and connect the M-406 stage without integrating it into the system.

### Getting the PI stages to work
* open PI Micro Move
* connect a C-884 with the correct serial number
* Assign axes:
  * 1st axis: M-112K033
  * 2nd Axis: L-406.40DG10
  * 3rd axis: M-112K033
  * 4th axis: M-116.DG
  * 5th axis: M-406.4PD
* Save settings permanently on the controllername
* Select all axes
* Hit Automatic for automatic referencing
* Switch on Servos and start referencing
* Set velocities:
  * M-112K033: 1.5 mm/s
  * L-406.40DG10: 3 mm/s
  * M-116.DG: 10 deg/s
  *  M-406.4PD: 15 mm/s
* move all linear stages to positions close to the center
  * M-112K033: 22.5 mm
  * L-406.40DG10: 50 mm
  * M-406.4PD: 50 mm
* close Micromove
* :warning: **For mesoSPIM-control to work, the same axis / stage assignments have to be set in the microscope
configuration file!**
