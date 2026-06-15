# Alignment of the mesoSPIM Ultra

### Description
This page describes the alignment procedure necessary when modifying a mesoSPIM V5 with the objective turret to turn it into 
a mesoSPIM Ultra. Parts of this 
procedure might also be necessary. The [version of mesoSPIM-control](https://github.com/ffvoigt/mesoSPIM-control/tree/mdibl-master) running this hardware has a variety of differences 
compared to the standard mesoSPIM software - make sure to have a closer look into the config file.

### Realignment of the excitation paths
* the excitation paths should be realigned after raising them using 30 mm spacers (P30/M):
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_20.jpg)

* use a digital indicator to make the breadboards carrying the excitation paths parallel to the optical axis 
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_1.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_2.jpg)

###  Adjusting the angle of the optical axis for the rotation stage 
* before the foldmirror DM1 inside the turret can be adjusted, the correct angle 
needs to be found
* attach long cage rods to the cube and attach a 60 mm cage plate to the front, attach  
long rods bridging both excitation paths as a reference

![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_3.jpg)

You can move the sample XYZ stage assembly out of the way

![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_10.jpg)
Move the focusing stage carefully as possible such that the cage plate almost touches the 
rods connecting both excitation paths. Angular misalignment shows up as a gap with varying
thickness
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_5.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_6.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_7.jpg)
After finding a good rotation angle, you can check with the 12x objective 
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_8.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_9.jpg)


* update the config file with the turret positions based on your measured angle in increments of 90 deg (e.g. when 
setting up a mesoSPIM Ultra, the alignment position was at 2 degrees, and the objectives are at 92, 182, and 272 degrees)

### Aligning the DM1 mirror inside the objective turret cube 
* the mirror inside the rotating objective turret cube is Detection Mirror 1 (DM1)
* :warning: make sure that the rotation alignment is complete before doing this step --
otherwise, the mirror will be set to an incorrect position
* attach a beam collimator to the top of the objective turret via a 60 mm -> 30 mm cage 
adapter. You can use the adapters from an excitation path (realignment will be necessary afterwards)
* attach a cage system to the front (similar as for the rotation alignment)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_15.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_16.jpg)
You can move the camera assembly to the rear and the stages to the side:
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_11.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_10.jpg)

Use the tip/tilt mirror mount screws to center the reflection on a diffusor plate:

![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_18.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_17.jpg)

### Centering the detection path above the turret cube 
Aim down the 60 mm cage plate and cube SM2 apertures to see where the detection tube lens is located relative to the apertures. This is the view when you are not aiming along the axis of the SM2 threads:
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_12.jpg)
This is the view when viewing correctly - the tube lens is decentered as the camera 
assembly is placed incorrectly.
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_13.jpg)
After moving the camera & fold mirror & tube lens it should look like this:
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_14.jpg)
Externally, the detection path looks like this:
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_19.jpg)

### Alignment of DM2 
* the other 2" fold mirror is DM2
* freeze the galvos (ETL tab in mesoSPIM-Control) and align the galvo offset such 
that the beam is in the center of the objective front lens aperture (when viewing the 
objective through the immersion cuvette filled with a medium) with either the 
4x or the 12x objective 
* alternatively, set the offset to 0 and rotate the galvos in their mounts 
* optimize ETL parameters if necessary (such that you have a nice thin line across the 
camera image)
* afterwards, use the DM2 vertical adjustment to center the beam on the horizontal 
red line in the mesoSPIM-Control camera window
* set ETL amplitude to 0 and visually position the focus in center of the objective 
front lens 
* use DM2 horizontal adjustment to center the beam waist on the crosshairs in the 
mesoSPIM-control camera window

### Position of the focus stage
* The M-406.4PD focus stage is positioned such that the objectives are in focus at stage positions around 85000 micron
(this is to have lots of space for backward movement for the objective turret rotation)

### General operation
Aspects of daily operation (ETL parameters, cuvette tip/tilt and cuvette position adjustment / "motorized correction collar" )
are described on a dedicated [page](mdibl_operation)
