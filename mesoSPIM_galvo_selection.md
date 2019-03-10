# Selection of galvo scanners for the mesoSPIM

## Overview of the optical path
![Excitation arm overview](images/optical_design/excitation_path_simple_overview.jpg)
Simplified overview of the mesoSPIM excitation arm (several additional fold mirrors
are missing here).

The mesoSPIM uses a galvo scanner in each arm to create the light-sheet
by scanning a Gaussian beam up and down.

## Galvo selection
The Galvos can be selected for 10 mm or 15 mm beam diameter with
the following advantages and disadvantages:

### 10 mm beam size (NA 0.1 in excitation)
:heavy_plus_sign: standard diameter for scanners, short delivery times as it is a stock item

:heavy_plus_sign: higher galvo frequencies possible (i.e. 199 Hz for Zoom 1)
which leads to better uniformity of the axial resolution

:heavy_minus_sign: the mesoSPIM is designed for 15 mm beam size, therefore, using a
10 mm beam will lead to a lower excitation NA (0.1 instead of 0.15) and possibly a marginally thicker light-sheet due to the lower NA

:heavy_minus_sign: lower NA means slightly worse shadow reduction (the lower the
  NA, the longer the shadow cone behind absorbing objects)

### 15 mm beam size (NA 0.15 in excitation)
:heavy_plus_sign: standard diameter for scanners, utilizes full excitation NA

:heavy_plus_sign: excellent shadow reduction due to higher excitation NA (see above)

:heavy_minus_sign: requires custom scanners from Scanlab or Cambridge Instruments
with long lead times

:heavy_minus_sign: needs custom electronics to be built

:heavy_minus_sign: larger scan mirrors are slower, this can lead to lower
feasible galvo frequencies before overheating (i.e. 99 Hz for Zoom 1)

[Link to Scanlab documentation](mesoSPIM_Scanlab_galvo_drivers.md)
