# Optical design of the mesoSPIM excitation arm

## Specifications
The optical path of the mesoSPIM was designed with the following parameters in mind:
* excitation wavelengths from 400-650 nm, ideally up to 750 nm
  - NIR wavelengths are a recent addition to allow using secondary antibodies conjugated to near-infrared fluorophores.
* a light-sheet that is up to 21 mm wide
  - this allows to fill the whole field-of-view of the MVPLAPO 1x objective in combination with a MVX-10 zoom body
* tunable-lens based refocusing with a tuning range of at least 21 mm (corresponding to the maximum FOV of the detection arm at zoom 0.63x)
* reduction of shadowing by using a scanned light-sheet approach
* to aid in shadow reduction, the 

## Overview

![Excitation arm in 3D](images/optical_design/excitation_path-zemax-3D.jpg)

| Component        | Order Number           | Description  |
| ---------------- |:----------------------:| :-----------|
| L1               | Thorlabs AC254-075-A-ML | Mounted 1' f=75 mm Achromat |
| L2   | Optotune EL-16-40  |   |
| L3 & L4   | QOptiq  |   |
| M1-M5     | Thorlabs BB1-E02      |   Elliptic 1' mirror |
| M6 | Galvo mirror      |     |
