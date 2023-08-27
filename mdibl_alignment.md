# Alignment of the MDIBL mesoSPIM

### Description
This page describes the alignment procedure necessary when modifying a mesoSPIM V5 with the objective turret. Parts of this 
procedure might also be necessary. The version of mesoSPIM-control running this hardware has a variety of differences 
compared to the standard mesoSPIM software - make sure to have a closer look into the config file.

### Realignment of the excitation paths
* the excitation paths should be realigned after raising them 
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
setting up the MDIBL mesoSPIM, the alignment position was at 2 degrees, and the objectives are at 92, 182, and 272 degrees)

### Aligning the DM1 mirror inside the objective turret cube 
* the mirror inside the rotating objective turret cube is Detection Mirror 1 (DM1)
* use the tip/tilt mirror mount to

### Aligning the tube lens focus 
* you can use the screws holding the F-Mount adapter of the Kinetix to rotate / level the 
* interestingly, when setting up 

### Alignment of DM2 
* the other 2" fold mirror is DM2
* freeze the galvos (ETL tab in mesoSPIM-Control) and align

### Position of the focus stage
* The M-406.4PD focus stage is positioned such that the objectives are in focus at stage positions around 85000 micron
(this is to have lots of space for backward movement for the objective turret rotation)

### General operation
Aspects of daily operation (ETL parameters, cuvette tip/tilt and cuvette position adjustment / "motorized correction collar" )
are described on a dedicated [page](mdibl_operation)

### Photos

![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_11.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_12.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_13.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_14.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_15.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_16.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_17.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_18.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_19.jpg)
![Alignment](images/mdibl/mdibl_mesoSPIM_alignment_20.jpg)


