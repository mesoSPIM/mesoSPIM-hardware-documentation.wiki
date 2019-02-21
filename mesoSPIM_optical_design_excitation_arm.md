# Optical design of the mesoSPIM excitation arm

## Specifications
The optical path of the mesoSPIM was designed with the following parameters in mind:
* excitation wavelengths from 400-650 nm, ideally up to 750 nm
  - NIR wavelengths are a recent addition to allow using secondary antibodies conjugated to near-infrared fluorophores.
* a light-sheet that fills a 21 mm field-of-view (FOV)
  - this allows to fill the whole FOV of the MVPLAPO 1x objective in combination with a MVX-10 zoom body and a Hamamatsu Orca Flash 4.0 V3 sCMOS camera
* tunable-lens based refocusing with a tuning range of at least 21 mm (corresponding to the maximum FOV of the detection arm at zoom 0.63x)
* reduction of shadowing by using a scanned light-sheet approach similar to early-generation
Lavision Ultramicroscopes (Ultramicroscope I)
* to aid in shadow reduction, the excitation NA should be at least 0.1, better: 0.15
* coalignment of both light-sheets should be easy

## Overview of the final system

![Excitation arm in 3D](images/optical_design/excitation_path-zemax-3D.jpg)

After passing through the shutter aperture, light from the fiber output is
collimated by L1 and then redirected to the electrically tunable lens (ETL). A 1:1 relay than reimages the ETL onto a galvo mirror (M6). By scanning the Gaussian beam in a single axis, a light-sheet is created using a f=50 mm DSLR objective (L5). For simplicity, L5
is drawn as a single paraxial lens instead of showing the internal structure of the
objective. The fold mirrors M1 to M5 render the system more compact. The colors indicate
the ray path at different positions of the scan mirror.

| Component        | Order Number           | Description  |
| ---------------- |:----------------------| :-----------|
| L1               | Thorlabs AC254-075-A-ML | f=75 mm, Ø1" Achromatic Doublet, SM1-Threaded Mount, ARC: 400-700 nm |
| L2   | Optotune EL-16-40-TC-VIS-5D-1-C  |  Tunable lens with focal power range: -2/+3 diopters |
| L3 & L4   | Qioptiq G063200000   | Achromatic doublet VIS ARB2; D=31.5; F=80; mounted  |
| L5   | Nikon AF-S 50 mm f/1.4 G   | DSLR objective used as a scanlens. The galvo mirror M6 is mounted in its back focal plane. |
| M1-M5     | Thorlabs BB1-E02      |   1" Broadband Dielectric Elliptical Mirror, 400 - 750 nm |
| M6 | Galvo mirror: Either Thorlabs GVS211/M (10 mm) aperture or Scanlab dynAXIS 3M (14 mm)    |     |

## Design rationale and decisions

### Using the MVX-10 in combination with the MVPLAPO 1x objective
Early tests showed that typical CLARITY-cleared mouse brains can expand up
to 20 mm in length. While most samples are much smaller than that, it is highly
beneficial to have a large FOV for sample positioning.

Initially, we used the MVPLAPO2x for light-sheet imaging, however, the
distortion at the edges was very noticable. We therefore compared the 1x and 2x
objectives and found the 1x to be better. While this limits the zoom range to
a minimum FOV of 2.1 mm, it has better overall image quality. In addition,
 we found that due to the significantly higher spherical
aberration at higher magnifications, very little imaging is actually done between 6.4x - 
12,6x using the 2x objective.

We compared the distortion properties using a test grid with 0.25 mm spacing
(Thorlabs R2L2S3P2 Grid Distortion Target, 1.5" x 1.5", 250 µm Grid Spacing).
The grid was immersed in 10 mm of immersion oil (Cargille Code 50350 nD=1.4587 fused silica matching oil) to simulate effects in the imaging cuvette. As the optical
system is not telecentric over the whole zoom range, the refraction at the cuvette
introduces additional distortion even if the objective is distortion-corrected.

![Above: Distortion measurements with a MVPLAPO1x](images/optical_design/MVPLAPO1X_grid.jpg)
Distortion measurements with the 1x Objective. At 2.5x, slight pincushion distortion
is visible.

![Above: Distortion measurements with a MVPLAPO2x](images/optical_design/MVPLAPO2X_grid.jpg)
Distortion measurements with the 2x Objective.
Especially between zoom 1x and 2x (corresponding to FOVs of 7 mm and 3.5 mm, respectively), massive distortion
and field curvature can be seen. This causes severe problems for tiled acquisitions.

**We therefore decided to use the MVPLAPO1x** and designed the excitation path
for the corresponding parameters. This has the additional advantage of
allowing easy exchange of imaging cuvettes as there is air all around the
sample chamber and due to the long working distance of the 1x objective (65 mm in air), exchanging
sample cuvettes to switch between clearing media is straightforward.

To reduce the impact of distortion, the current generation of Lavision Ultramicroscopes
is sold with special dipping caps for the MVPLAPO 2x containing lenses for field-flattening and distortion reduction (if a MVX-10 zoom body is used).
A similar approach would be possible with a mesoSPIM - due to the horizontal geometry, however, the dipping cap would need to be part of the sample chamber.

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

### Shadow reduction in light-sheet microscopes
A classical artifact in light-sheet microscopy are shadows caused by
partial absorption or refraction of the light-sheet as it penetrates
through the sample. One way to reduce the impact of shadows during
acquisition is to pivot the light-sheet in the excitation plane.
In this way, the shadows are "filled in" by illumination from different
angles. This method was first published by [Huisken & Stanier in 2009](https://www.osapublishing.org/ol/abstract.cfm?uri=ol-32-17-2608))
and is termed multidirectional SPIM or "mSPIM".
Other approaches use post-processing of the datasets. Depending on the
quality of the desired reduction in shadows, such methods range from
Fourier filtering of the images to variational stationary noise removal.
Especially when both very fine and coarse structures are supposed to be visualized,
proper removal of stripe artifacts without introducing
other artifacts can be computationally very intensive.

![Shadow reduction: Comparison](images/optical_design/shadow_reduction.jpg)
Comparison of images of a Thy-1 YFP mouse brain cleared with the CLARTIY
method in a standard light-sheet microscope using a cylindrical lens (left)
to a multidirectional SPIM (right). In the case on the left, shadows (for
  example caused by bubbles) are visible throughout the plane. With mSPIM,
  the illumination is very homogeneous. In both cases, the intensity
  gradient (left-to-right) is caused by bulk absorption in the sample
  (the light-sheet is entering from the left).

**We therefore decided that a mesoSPIM should provide raw data of the best
possible quality, so we opted for a excitation path with build-in shadow
reduction.** This way, users do not have to worry about shadowing
(unless very large structures obstruct the light-sheet on its way.) and
data does not need to undergo lengthy processing before it can be visually
inspected.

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

However, the 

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
