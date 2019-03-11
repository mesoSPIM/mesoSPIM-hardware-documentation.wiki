# Setting up the sample XYZ stages

## Overview
![XYZ Stages](images/cad/V4/setup/mesoSPIM-V4-sample-stages-1600.jpg)

**Overview of the mesoSPIM V4 sample stages:**

## Step-by-step guide

### Attach a X95 carrier/corner connector to the bottom of the bird house

### Mount the bird house on a FLS95 rail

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
