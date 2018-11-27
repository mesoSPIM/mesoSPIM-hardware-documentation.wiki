# mesoSPIM coalignment of both lightsheets

### Principle:
The optical path of the mesoSPIM is set up in a way to streamline co-alignment of both light-sheets. This is done by having an additional linear stage controlling the light-sheet tilt. The "weird"
folding of the beam path of the mesoSPIM excitation path is caused by
the need to put this linear stage in.

### Coalignment of both light-sheets
* use a test sample that is very transparent and very homogenous in index
  - e.g. [beads in agarose](mesoSPIM_preparing_test_samples)
* pick one side as master and align the other side relative to it
  - in the mesoSPIM-control software, go to the alignment tab and click "Run lightsheet switching mode"
  - the microscope will now switch the shutter between images
  - using the alignment screw on M5 that is closest to L4, adjust both the tilt and offset of the lightsheet till both light-sheets overlap in the center of the image
  - using the linear stage, adjust the tilt of the light-sheet till both light-sheets overlap at the edges of the image
  - usually, several iterations of the last two steps are necessary

### Tips and tricks
* even the smallest index variations and slight cuvette rotation (<1 degree) can lead to misalignment of two very thin light-sheets
* when changing immersion media or clearing methods, realignment of both light-sheets relative to each other is likely to be necessary
