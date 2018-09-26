# Optical design of the mesoSPIM excitation arm

## Specifications
The optical path of the mesoSPIM was designed with the following parameters in mind:
* excitation wavelengths from 400-650 nm, ideally up to 750 nm
  - NIR wavelengths are a recent addition to allow using secondary antibodies conjugated to near-infrared fluorophores.
* a light-sheet that is up to 21 mm wide
  - this allows to fill the whole field-of-view of the MVPLAPO 1x objective in combination with a MVX-10 zoom body
* tunable-lens based refocusing with a tuning range of at least 21 mm (corresponding to the maximum FOV of the detection arm at zoom 0.63x)
* reduction of shadowing by using a scanned light-sheet approach similar to early-generation
Lavision Ultramicroscopes (Ultramicroscope I)
* to aid in shadow reduction, the excitation NA should be at least 0.1, better: 0.15

## Overview

![Excitation arm in 3D](images/optical_design/excitation_path-zemax-3D.jpg)

After passing through the shutter aperture, light from the fiber output is
collimated by L1 and then redirected to the ETL. A 1:1 relay than reimages the
ETL onto a galvo mirror (M6). By scanning the Gaussian beam in a single axis,
a light-sheet is created using a f=50 mm

| Component        | Order Number           | Description  |
| ---------------- |:----------------------| :-----------|
| L1               | Thorlabs AC254-075-A-ML | f=75 mm, Ø1" Achromatic Doublet, SM1-Threaded Mount, ARC: 400-700 nm |
| L2   | Optotune EL-16-40-TC-VIS-5D-1-C  |  Tunable lens with focal power range: -2/+3 diopters |
| L3 & L4   | Qoptiq G063200000   | Achromatic doublet VIS ARB2; D=31.5; F=80; mounted  |
| L5   | Nikon AF-S 50 mm f/1.4 G   | DSLR objective used as a scanlens. The galvo mirror M6 is mounted in its back focal plane. |
| M1-M5     | Thorlabs BB1-E02      |   1" Broadband Dielectric Elliptical Mirror, 400 - 750 nm |
| M6 | Galvo mirror: Either Thorlabs GVS211/M (10 mm) aperture or Scanlab dynAXIS 3M (14 mm)    |     |
