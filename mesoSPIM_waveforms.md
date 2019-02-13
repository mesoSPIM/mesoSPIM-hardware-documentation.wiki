# mesoSPIM waveforms

## Overview
![Waveform overview](images/waveforms/mesoSPIM_waveform_overview_V3.svg)

Timing diagram of the mesoSPIM waveforms: The camera trigger starts the rolling shutter, which is synchronized to a sweep of the tunable lenses. At the same time, the light-sheet is created by rapidly scanning a Gaussian beam using the galvo scanners. While the exposure is running, the laser is set to a constant intensity and switched off between frames. During the same interval, the camera frame is read out and the z-stage can advance.
