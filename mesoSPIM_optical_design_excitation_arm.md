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
* coalignment of both light-sheets should be easy

## Overview of the final system

![Excitation arm in 3D](images/optical_design/excitation_path-zemax-3D.jpg)

After passing through the shutter aperture, light from the fiber output is
collimated by L1 and then redirected to the ETL. A 1:1 relay than reimages the
ETL onto a galvo mirror (M6). By scanning the Gaussian beam in a single axis,
a light-sheet is created using a f=50 mm DSLR objective.

| Component        | Order Number           | Description  |
| ---------------- |:----------------------| :-----------|
| L1               | Thorlabs AC254-075-A-ML | f=75 mm, Ø1" Achromatic Doublet, SM1-Threaded Mount, ARC: 400-700 nm |
| L2   | Optotune EL-16-40-TC-VIS-5D-1-C  |  Tunable lens with focal power range: -2/+3 diopters |
| L3 & L4   | QOptiq G063200000   | Achromatic doublet VIS ARB2; D=31.5; F=80; mounted  |
| L5   | Nikon AF-S 50 mm f/1.4 G   | DSLR objective used as a scanlens. The galvo mirror M6 is mounted in its back focal plane. |
| M1-M5     | Thorlabs BB1-E02      |   1" Broadband Dielectric Elliptical Mirror, 400 - 750 nm |
| M6 | Galvo mirror: Either Thorlabs GVS211/M (10 mm) aperture or Scanlab dynAXIS 3M (14 mm)    |     |

## Design rationale and decisions

### Using the MVX-10 in combination with the MVPLAPO 1x objective
Early tests showed that typical CLARITY-cleared mouse brains can expand up
to 20 mm in length.

*TODO: Show distortion comparison figure of the 1x and 2x*

*TODO: Mention distortion correcting dipping caps of the newer Lavision*

Therefore, the decision was taken to utilize the MVPLAPO 1x objective.

### Digitally scanned light-sheets vs. light-sheets generated using cylindrical lenses

The first [SPIM](http://science.sciencemag.org/content/305/5686/1007) used
cylindrical lenses for the generation of the light-sheet. In such a system,
changing the lateral size of the sheet (for example, to accomodate detection
objectives with different field-of-views), requires either truncation of the beam
using an aperture mask or elliptical beam-shaping. In a zoom system as used with
the mesoSPIM, the light-sheet width has to be changed by a factor of 10x, which
poses a challenge for optical design. In addition, reshaping a Gaussian beam
into a light-sheet in this way usually leaves the Gaussian profile intact, which
means that there is an intensity fall-off towards the edges of the FOV.

While more complicated beam-shaping techniques are possible (such as the
conversion of a Gaussian beam profile to a Top-hat profile by aspheric
lenses), this is challenging because the system has to perform well over a wide
range of wavelengths.

In a digitally scanned light-sheet microscope ([DSLM](http://science.sciencemag.org/content/322/5904/1065)),
the illumination profile is flat up to the edges.
For imaging living samples, a SPIM design can have benefits compared to a
DSLM in terms of photobleaching and phototoxicity as the peak power of the
illumination is much lower. For imaging, fixed samples as in a mesoSPIM, this
is less critical.

### Shadow reduction in a DSLM
*TODO: Show what Shadows look like*

*TODO: mesoSPIM users should not know how severe shadows can be*

*TODO: cite scientific reports*

### Making light-sheet co-alignment easy
Co-alignment of two counter-propagating light-sheets is a classical problem
in light-sheet microscopy. In a DSLM, the tilt of
the light-sheet can be changed by translating the beam over the
aperture of the excitation objective.
Especially for light-sheet microscopes with high NA in detection (such as a Bessel
beam [instrument](https://www.nature.com/articles/nprot.2014.087)), this is
highly beneficial.

![Excitation arm in 3D](images/optical_design/adjusting_light-sheet_tilt.jpg)
By putting the last mirror on a linear stage and translating it along the
direction of the input beam, a varying the tilt of the light-sheet becomes possible.
In the ideal case, the tilt is clean (i.e. the pivot point of the light-sheet inside
  the sample does not move depending on the pivot angle.) In reality, the pivot
  point moves - one reason being that the high-index medium inside the sample
chamber induces refraction of the excitation light-sheet which shifts the pivot point.


### Achromatism and imaging in cleared tissue
*In a mesoSPIM, only a single wavelength is on at a time*

*multi-wavelength imaging needs refocusing of the detection arm*

*multi-wavelength imaging needs multiple cameras*

*multi-wavelength imaging needs different ETL parameters*

### ETL-based focusing needs a relay



### Basic layout of the excitation path
![Excitation arm overview](images/optical_design/excitation_path_simple_overview.jpg)

### Selecting a scan lens

*Show how to make a DSLR lens telecentric*

*What is the advantage of telecentricity here: ETL focusing and shadow direction,
different immersion media and illumination brightness, varying NA of the exctiation beam*
