# Optical Design of the mesoSPIM

## Overview.
A mesoSPIM is comprised of two (left & right) excitation arms and a detection arm.

### Axially scanned light-sheet microscopy
The key capability of the current generation of mesoSPIM instrument is
axially scanned light-sheet microscopy (ASLM). Learn more about ASLM on
the [mesoSPIM webpage](http://mesospim.org/aslm/).

### Excitation arm
![Excitation arm overview](images/optical_design/excitation_path_simple_overview.jpg)
Simplified overview of the mesoSPIM excitation arm (several additional fold mirrors
are missing here).

The excitation arms each contain an electrically tunable lens (ETL) and a galvo scanner - the tunable lens allows repositioning of the waist location of the light-sheet within the sample. The galvo scanner is used to generated the light-sheet my scanning a Gaussian beam up and down. A 1:1 relay is used in between ETL and galvos - this ensures telecentric imaging conditions while moving the waist location. For further information regarding the
use of such a relay, see the [Optotune white paper on ETLs in microscopy](https://www.optotune.com/images/products/Optotune-focus-tunable-lenses-for-widefield-confocal-2-photon-and-light-sheet-microscopy.pdf) and a [BioPhotonics article](https://www.photonics.com/Article.aspx?AID=57323).

A detailed description of the mesoSPIM excitation arm can be found [[here|mesoSPIM_optical_design_excitation_arm]]

### Detection arm
The detection arm consists of a Olympus MVX-10 zoom macroscope equipped with
a Ludl filterwheel and a Hamamatsu Orca Flash 4.0 camera.

![Detection arm overview](images/cad/v5/mesoSPIM-V5-detection-path-1600.jpg)
Overview of the mesoSPIM detection arm.

A detailed description can be found [[here|mesoSPIM_optical_design_detection_arm]].
