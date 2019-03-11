# Setting up the mesoSPIM excitation path

## Overview: Optics and alignment
![Excitation path overview](images/optical_design/excitation_path.jpg)
**Overview of the excitation path:**
After passing through the shutter aperture, light from the fiber output is
collimated by L1 and then redirected to the electrically tunable lens (ETL). A 1:1 relay than reimages the ETL onto a galvo mirror (M6). By scanning the Gaussian beam in a single axis, a light-sheet is created using a f=50 mm DSLR objective (L5). For simplicity, L5
is drawn as a single paraxial lens instead of showing the internal structure of the
objective. The fold mirrors M1 to M5 render the system more compact. The colors indicate the ray path at different positions of the scan mirror.

![Excitation path overview](images/excitation_path/excitation-path-overview-simplified-1600.jpg)
**Unfolded design of the excitation path:** To illustrate the steps of
the alignment procedure, we are going to use this unfolded drawing
of the excitation path.

## Overview: Optomechanics
![Excitation path overview](images/excitation_path/mesoSPIM_both_excitation_paths.jpg)
The excitation path consists of two symmetric units, each placed on a movable 15 x 15 cm breadboard ([Thorlabs TBB1515/M](https://www.thorlabs.com/thorproduct.cfm?partnumber=TBB1515/M)). The excitation
paths are identical for mesoSPIM Version 4 and 5, therefore, most images are from Version 4 and some renderings are for Version 5.

Before starting on the excitation path it's a good idea to read the [general alignment notes](general_alignment).
It's helpful to place a piece of packing foam on the air table on which to rest delicate parts for short periods
![Excitation path](images/room_layout/foam_on_airtable.jpg)

### Overview renderings (mesoSPIM V4 and V5)
![mesoSPIM_V5_excitation_path_overview](images/excitation_path/mesoSPIM_V5_excitation_path_overview.jpg)

![mesoSPIM_V5_excitation_path_top.jpg](images/excitation_path/mesoSPIM_V5_excitation_path_top.jpg)
**Please use these renderings as a reference for placing components**

## Alignment: Overview and rationale
After setting up a excitation path, the follwing conditions should be
met:
* The excitation light-sheet is orthogonal to the detection axis.
* The distance from M6 (the galvo scanner) to L5 is such that M6 is located in the back focal plane (BFP) of L5. This means that the scanned beam should be telecentric.
* The distances of L2 (ETL), L3, L4 and M6 are set such that L3 and L4 reimage the ETL onto the galvo scanner M6. This means that M6 is in the back focal plane of L4 and the ETL is in the back focal plane of L3.
* The distance between L1 and the fiber output is set so that the beam is collimated for at least one wavelength.

In order to achieve this, a series of alignment steps in the **forward direction** (fiber output to scan lens L5) and in the **backward direction**
(L5 to fiber output) along the optical path have to be carried out. We
will refer to these as **forward alignment** and **backward alignment**.

As a light-source for backward alignment, we will use an additional
fiber collimator as described [here](general_alignment). The collimator can be
attached to either the multi-wavelength combiner or an extra laser, for example a helium-neon laser.

### Wavelength selection for alignment
You should do all alignment steps with a wavelength in the middle of the
wavelength range of your multi-wavelength laser combiner. For example, in a
system with 405, 488, 515, 561, 594, and 640 nm excitation lines, 515 or
561 are good options.

* :warning: **Make sure that the selected laser line produces a stable high-contrast fringe pattern on the shear plate.** If the fringe pattern drifts and jumps without any mechanical movement, the laser is **mode-hopping** and might need more time to warm up. If this does not stop after a warm-up period, another laser line might be better suited.
* :warning: **Some laser lines do not produce high contrast fringe patterns** For example, high-power (>100 mW) 488 nm lasers tend to be
multi-mode instead of single-mode which leads to washed-out fringes. Select a different laser line instead. DPSS lines, on the other hand, usually produce
very nice fringes.
* :warning: **The mesoSPIM excitation path has chromatic aberrations.** While the used components (Achromats, scan lens) are all chromatically corrected in
the visible part of the spectrum, the mesoSPIM excitation path as a whole has
axial chromatic aberration (in the language of optical design, the path is not apochromatic as in a modern confocal microscope). This is not critical, as the
electrically tunable lenses (ETLs) can be used to correct for this by applying
an offset voltage. Just select a laser wavelength in the middle of your
planned excitation lines.

## Step-by-step guide

### Mount the moveable breadboard on the posts
Use the digital indicator to make the breadboard parallel to the
central FLS-40 rail (see [[General alignment tips and tricks|general_alignment]]). Tighten the screws attaching the breadboard
to the posts, but do not lock the breadboard down. Move the digital
indicator along the FLS-95 rail (on a dedicated X-95 carrier) and
make the long side (the one facing the FLS-95 rail) parallel to the detection axis. Repeat this step for the second excitation path.

* :warning: **For small adjustments**, it can be helpful to knock against
the breadboard (not fully tightened down) to induce small rotations.

### Mount the scanner mounts on the moveable breadboards
Insert set-screws into the scanner mount (it's easier to do this now) until they just protrude into the ER post holes.
Shown below is an image of a ThorLabs scanner mount screwed onto the left excitation path. Also attached is the base for the translation stage.
![Excitation path](images/excitation_path/ThorScannerAndTranslatorMount_only.jpg)
Use the digital indicator and indicate against the surface of the galvo
mount facing the central FLS-95 rail.

### Add the raised FLS-40-rail
The raised FLS40-rail is placed on a 55 mm post (consisting of 1x [RS2P/M](https://www.thorlabs.com/thorproduct.cfm?partnumber=RS2P/M) post and 1x 5 mm spacer [PS5M](https://www.thorlabs.com/thorproduct.cfm?partnumber=PS5M). The 50 mm post has to be screwed in with the top part to allow for sufficient clearance to the galvo mount. The location of the posts depends on the galvo mount, for a standard Thorlabs / Citizen Chiba mount, the image below shows the placement.
![mesoSPIM_V5_excitation_path_top.jpg](images/excitation_path/mesoSPIM_V5_excitation_path_top.jpg)

For Scanlab mounts, the posts should be clear of the airflow from the cooler.

### Mount the manual linear stage
The 25 mm linear stage ([Thorlabs XRN25C/M](https://www.thorlabs.com/thorproduct.cfm?partnumber=XRN25C/M)) can then be placed on the base plate.
The linear stage is mounted in two steps: First, attach the base plate,
second: Mount the linear stage. The dovetail allows coarse lateral
movements of the stage.

### Setting up the scanner rotation
![Excitation path](images/excitation_path/galvo_rotation_alignment-1024.jpg)

The scanner should be rotated in its mount so that the beam is on axis if 0V are applied. **When doing this step, is important to check again and again that the scanner is truly at 0V**. Often, galvo scanners will move to a non-zero position when switched off.

Leveling the holder 30 that will carry the alignment collimator / laser.
![Excitation path](images/excitation_path/IMG_7365_scaled.jpg)

Connect the Galvo scanner to a source with 0V / short the input to GND:
![Excitation path](images/excitation_path/IMG_7368_cropped_scaled.jpg)

Put the alignment collimator into the holder 30 and stop the beam down to <10 mm diameter using an adjustable iris. Make sure that the beam hits the scan mirror in the center using the manual linear stage.
![Excitation path](images/excitation_path/IMG_7377_scaled.jpg)

Attach a spare 60 mm cage plate and a few rods to be able to insert a 60 mm alignment target. Rotate the galvo scanner so that the beam is centered on the alignment target.
![Excitation path](images/excitation_path/IMG_7382_scaled.jpg)

Depending on how you set up the system, do the same for the other excitation path:
![Excitation path](images/excitation_path/IMG_7385_scaled.jpg)

### Mount the Nikon excitation lenses in their 60 mm cage plates
Attach the cage plate to the scanner mount using two ER posts (each composed of an ER2 and an ER05).
The posts are secured to the scanner mount using set-screws.

### Making the excitation lens mounts parallel to the main rail
![Excitation path](images/excitation_path/IMG_6650_cropped_scaled.jpg)
![Excitation path](images/excitation_path/IMG_6649_cropped_scaled.jpg)
![Excitation path](images/excitation_path/IMG_6651_cropped_scaled.jpg)
This is done using the digital indicator by indicating against the
surface of the cage plate. Here, there is only 0.007 mm difference across
the length of the cageplate - usually everything below 0.02 mm is ok.

### Setting the distance of M6 and L5 (Galvo to Scan lens)
![Excitation path](images/excitation_path/scan_lens_to_galvo_distance_alignment-1024.jpg)
**To align the distance between M6 and L5**, a parallel (collimated) beam is sent through L5. By focusing it on M6, the distance is set such that
telecentric scanning conditions can be reached. This is an example
of **backward alignment**

### Setting up the alignment collimator on the main rail
![Excitation path](images/excitation_path/IMG_7344_scaled.jpg)
Ensure the exiting beam is collimated.
![Excitation path](images/excitation_path/IMG_7348_scaled.jpg)

### Using the alignment collimator to set the distance between the 50 mm lenses and the scanners
To achieve this you will need to move the focus ring, which is the inner plastic ring next to the external lens body.
As you turn it, you will see the numbers move on the window in the lens body.
![Excitation path](images/excitation_path/IMG_7354_scaled.jpg)
![Excitation path](images/excitation_path/IMG_7358_scaled.jpg)
![Excitation path](images/excitation_path/IMG_7352_scaled.jpg)

### The parallel beam from the alignment collimator should be focused on the scanners
![Excitation path](images/excitation_path/IMG_7359_crop_scaled.jpg)
![Excitation path](images/excitation_path/IMG_7359_scaled.jpg)
![Excitation path](images/excitation_path/IMG_7362_scaled.jpg)

### M4 alignment: Overview
![Excitation path](images/excitation_path/M4-alignment-1024.jpg)
In the next series of steps, the M4 mirror is inserted and aligned.
This is done using an alignment collimator with fold mirror attached
to the raised FLS-40 rail.

### Mounting the M4 mirror in the 30 mm cage
![Excitation path](images/excitation_path/IMG_7420_cropped_scaled.jpg)
By pressing the cage onto the flat optical table and against a spare 30 mm cage plate / microbench plate, the 40 mm FLS-40 carrier can be mounted without an offset.
![Excitation path](images/excitation_path/IMG_7421_cropped_scaled.jpg)


### Adding the M4 mirror to the rail
Add the 150 mm rail supported on each end by an RS2P/M post and PS5/M spacer.
Add to the rail two irises mounted in 30 mm cage plates and the alignment beam, as shown below.
Note that mounting the irises to the cage plates requires you to have modified cage plates threaded for ThorLabs SM1 components.
Tighten the carriages and ensure beam is travelling straight down the rail.
Do this by closing down the first iris to about 10 mm and then checking this is centred on the second iris.
It ought to be very close.
You can tweak the beam path by nudging the SM1 tubes holding the collimator.

![Excitation path](images/excitation_path/IMG_7415_scaled.jpg)
![Excitation path](images/excitation_path/IMG_7419_scaled.jpg)
Now you can replace the second iris with mounted mirror M4.
Add two ER4 rods and align the beam with them using M4.
Use the middle fine adjuster to translate the beam at the near position and the other two adjusters to tilt the beam at the far position.
![Excitation path](images/excitation_path/IMG_7400_cropped_scaled.jpg)


### Setting the cube up relative to the scanner mount
As the scanner mount is also 40 mm wide, a cage plate can be used as a reference to set up the 40 mm cube correctly on the raised FLS-40 rail:
![Excitation path](images/excitation_path/IMG_7423_cropped.jpg)
![Excitation path](images/excitation_path/IMG_7428_cropped.jpg)
![Excitation path](images/excitation_path/IMG_7437_cropped_scaled.jpg)

### Centering the beam after M4
![Excitation path](images/excitation_path/IMG_7439_cropped_scaled.jpg)

### Putting the M5 mount in
Using a spare plate, it is possible to make the cube and the holder 30 carrying M5 flush:
![Excitation path](images/excitation_path/IMG_7440_cropped_scaled.jpg)

Overview of the alignment laser attached to the raised FLS-40 rail.
![Excitation path](images/excitation_path/IMG_7442_scaled.jpg)
![Excitation path](images/excitation_path/IMG_7446_scaled.jpg)

### L4 alignment (L4-M6 distance): Overview
![Excitation path](images/excitation_path/L4-alignment-1024.jpg)

As noted above, the distance between L4 and M6 (the galvo)
needs to be the focal length of a L4. This allows the L3-L4 relay to reimage the focusing action of the tunable lens into the back focal plane of the
scan lens. For this, an alignment collimator is placed on the raised
FLS-40 rail and used at full beam size. By directing the beam via M4
to L4 and onto M6, the spot size on M6 can be used to set this distance.

### Putting L4 in and adjusting the L4-M6 distance
![Excitation path](images/excitation_path/IMG_7532_cropped_scaled.jpg)
Direction matters:
![Excitation path](images/excitation_path/IMG_7449_scaled.jpg)

Move L4 in the cube back and forth till the spot on the scanner (M6) is minimal in size.
![Excitation path](images/excitation_path/IMG_7451_cropped_scaled.jpg)

L4 insertion
![Excitation path](images/excitation_path/IMG_7536_cropped_scaled.jpg)

L4 to M6 adjustment
![Excitation path](images/excitation_path/IMG_7543_scaled.jpg)

### Overview: Collimating the 1:1 relay between galvo and ETL
![Excitation path](images/excitation_path/L3_alignment-1024.jpg)
The next step is to set the distance between L3 and L4 correctly.
For this, an alignment collimator and a shear plate can be used.

### Collimating the 1:1 relay between galvo and ETL
L3 and L4 form a 1:1 pupil relay between the tunable lens and galvo scanner.
The flint (negative) elements should face each other.

Take M5 out again and put the alignment collimator up so that the beam enters L3 and gets reflected by M4 along the raised FLS-40 rail.
![Excitation path](images/excitation_path/IMG_7453_scaled.jpg)

Then, put in the lens mount carrying L3 and attach / place a
shearing interferometer in the beam path.
![Excitation path](images/excitation_path/IMG_7455_cropped_scaled.jpg)
![Excitation path](images/excitation_path/IMG_7457_scaled.jpg)

Another way of adding a collimator to set the L4 to L3 distance:
![Excitation path](images/excitation_path/IMG_7549_cropped_scaled.jpg)


### Assembling the ETL path
Both the ETL and the laser collimator path are based on
Thorlabs [CPVM](https://www.thorlabs.de/thorproduct.cfm?partnumber=CPVM)
vertical cage system mounting plates. To be able to have independent
cage systems to the top and bottom of this plate, each side has two cage rods. First, put 2 4-inch 6-mm rods in the bottom 30 mm cage holes, fix them and ensure they are flush with the top surface.

![Excitation path](images/excitation_path/IMG_7467_cropped.jpg)
![Excitation path](images/excitation_path/IMG_7469_cropped.jpg)

Then, center the XY mount for the ETL and insert two 1-inch cage rods in the bottom threads:

![Excitation path](images/excitation_path/IMG_7471_cropped_scaled.jpg)

You can attach the ETL via a C-Mount to SM1-adapter. The two inpendent rod systems now allow independent movement of the axial ETL-position without affecting the position of the folding mirrors M1 and M2.
![Excitation path](images/excitation_path/IMG_7475_cropped_scaled.jpg)

### Adding the ETL path
The ETL path can then be inserted. You can use an additional carrier on the FLS-40 rail to allow removal of L3 without changing its position.
![Excitation path](images/excitation_path/IMG_7462_cropped.jpg)

![Excitation path](images/excitation_path/IMG_7586_mirrored_cropped_scaled.jpg)

Make sure that the fold mirror (M3) is on top of the ETL aperture and directs the beam downwards. One way of accomplishing this is to remove L3 from the 35 mm cage plate (which means L3 needs to be collimated again). You can also "mark"
the position of L3 by clamping an additional FLS40 carrier to the rail.

![Excitation path](images/excitation_path/IMG_7465_cropped.jpg)

### Overview: Setting the distance from L3 to the ETL
![Excitation path](images/excitation_path/L3_to_ETL_distance_alignment-1024.jpg)
To adjust the distance between L3 and the ETL, direct a collimated beam through
L3 (in the "backwards"-direction) and move the ETL up and down.

### Setting the distance from L3 to the ETL
By sending a collimated laser beam through L3, the ETL can be positioned in the back focal plane of L3. When sending a focused laser beam into the ETL, you can see a series of reflection off the top coverglass, tunable membrane, and bottom cover glass. Adjust the height of the XY stage unit by moving the cage rods in the CPVM plate so that the reflection off the membrane is small / coincides with the focus. This places the ETL in the back focal plane.
![Excitation path](images/excitation_path/IMG_7479_scaled.jpg)
As soon as the laser collimator is placed right next to the ETL
path, the tightening screw for the cage rods is not accessible anymore. Therefore, it is best to pre-tighten the rods so that they require some force to be moved and only tighten the outer rod after the distance has been set.
![Excitation path](images/excitation_path/IMG_7589_mirrored_cropped_scaled.jpg)

### Adding the laser collimator and L1.
Use another CPVM plate to set up the laser collimator. Add two 4-inch cage rods to the bottom, and screw in the 75 mm collimation lens on the bottom side.

Add the laser shutter with its cageplate and a standard SM1 cage plate with the SM1FCA fiber adapter. Fixate the SM1FCA and the shutter inside their respective cageplates so that their distance is minimal.

A SM1L10 tube and a SM1V10 adjustable lens tube can be used to move the entire stack of the two cage plates axially for collimation under control of a shearing interferometer.

![Excitation path](images/excitation_path/IMG_7485_scaled.jpg)

### Adding M1 and M2
M1 and M2 can then be added to the bottom cage rods suspended below both CPVM plates. Their height above the optical table does not matter. Adjust the position and rotation of M1 so that the laser beam footprint is centered on M2, then align the beam through the ETL so that it propagates along the axis of the raised FLS-40 rail.
An iris with a SM1 cageplate on a FLS40 carrier might help with that.

![Excitation path](images/excitation_path/IMG_7519_scaled.jpg)

### Testing the scanned beam
![Excitation path](images/excitation_path/IMG_6234_scaled.jpg)
![Excitation path](images/excitation_path/IMG_6235_scaled.jpg)

### Second path
After the second path has been set up and aligned in the same way,


### Test of the coalignment of both sides by pushing rods through
![Excitation path](images/excitation_path/IMG_6246_cropped_scaled.jpg)

### Additional images

![Excitation path](images/excitation_path/IMG_7551_mirrored_cropped_scaled.jpg)
![Excitation path](images/excitation_path/IMG_7560_mirrored_cropped_scaled.jpg)


![Excitation path](images/excitation_path/IMG_7568_mirror_scaled.jpg)
![Excitation path](images/excitation_path/IMG_7587_mirrored_scaled.jpg)
