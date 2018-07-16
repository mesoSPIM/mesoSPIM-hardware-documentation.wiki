# General alignment: Tips and tricks

## Ressources
Sadly, there are only few good ressources on how to align optical systems, a few are:
* [Philip Hobbs: Building Electro-Optical Systems: Making It all Work, 2nd Edition, Wiley 2009](https://www.amazon.com/Building-Electro-Optical-Systems-Making-Work/dp/0470402296)
* [The chapter on optical alignment (written by Rainer Heintzmann) in: Ulrich Kubitschek: Fluorescence Microscopy: From Principles to Biological Applications, Wiley, 2017](https://www.amazon.com/Fluorescence-Microscopy-Principles-Biological-Applications/dp/3527338373/)

## Tools of the trade

### Alignment lasers and collimators
The mesoSPIM uses multi-laser combiners which are coupled into a single-mode fiber.

For example, this collimator is build from the following parts:
* FLS40 20 mm carrier
* Microbench plate with SM1 thread (Custom)
* S120-FC FC/PC Fiber Adapter Cap with Internal SM1 (1.035"-40) Thread (Thorlabs)
*
* AC254-100-ML

![Alignment collimator](images/general_alignment/IMG_6569_cropped_scaled.jpg)

**When building fiber collimators, please be aware of the difference
between FC/PC and FC/APC connectors** -- if an angled (APC) fiber is inserted into a straight (FC/PC) connector, the beam will exit at an angle.

### Shear plates / shearing interferometers
To collimate a monochromatic laser beam without sending it across the room and measuring its diameter on the wall, a shearing interferometer is extremely helpful. Using it, the collimation state of a beam can be inferred form the rotation of a fringe pattern or offset of two fringe patterns against each other. They are produced by various manufacturers, including [Thorlabs](https://www.thorlabs.de/newgrouppage9.cfm?objectgroup_id=2970) and are very compact, thus allowing collimation checks in part of the setup that would be hard to reach otherwise.

Please familiarize yourself with the function of shearing interferometers [here](https://www.thorlabs.de/newgrouppage9.cfm?objectgroup_id=2970).
