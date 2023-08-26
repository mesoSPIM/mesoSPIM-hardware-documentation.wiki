# MDIBL mesoSPIM: Overview

### Description
In mid-2023, the [MDIBL mesoSPIM](https://lmf.mdibl.org/?page_id=2643) run by the [Murawala lab](https://murawalalab.mdibl.org/)
was upgraded with a special detection path:
* an objective turret with a 1.1 x, 4x, and 12x [Miltenyl Biotec](https://www.miltenyibiotec.com/US-en/products/ultramicroscope-blaze.html) objectives
* [ZWO 7 x 2" filter wheel](https://astronomy-imaging-camera.com/product/zwo-efw-5-x-2%e2%80%b3or-7-x-2%e2%80%b3/)
* Olympus SWTLU-C tube lens [(sold by Edmund optics)](https://www.edmundoptics.com/p/olympus-wide-field-tube-lens-180mm-focal-length/34693/)
* [Teledyne Photometrics Kinetix](https://www.photometrics.com/products/kinetix-family/kinetix) camera with 3200 x 3200 pixels

### Concept / key differences to standard mesoSPIM V5 setups
* The Lavision objectives are specifically designed as dipping lenses for organic solvents. The way the correction collar on 
these objectives works is by moving a flat front window along the optical axis. This changes the ratio of optical path in air (between the window and internal lenses) and the optical path inside the medium to minimize spherical aberration.
* To motorize this function, the cuvette wall of the immersion cuvette can be translated 
* Especially the 4x and 12x objectives require different cuvette positions for optimium image quality as their working 
distances are different (approx 16 vs. 10 mm)
* the Kinetix camera has a bigger chip than the Hamamatsu Orca
* 
* because of these changes the microscope runs a [forked version of mesoSPIM-control](https://github.com/ffvoigt/mesoSPIM-control/tree/mdibl-development-2)

### :warning: Important :warning:
* :warning: To switch between objectives, the focusing stage should move backward to a safe rotation position. Then, the objective 
turret should rotate automatically and the focusing stage moves back to focus position. The safe rotation position can be set 
in the config file.
* :warning: Be aware that the cuvette stage moves when changing objectives. 
* :warning: 

### Key components
* [[Parts list|mdibl_partslist]]
* [[Objective Turret|mdibl_objective_turret]]
* [[Filterwheel|mdibl_filterwheel]]
* [[Camera assembly|mdibl_camera]]
* [[Alignment|mdibl_alignment]]

### Key steps in the installation
* raising the excitation path
