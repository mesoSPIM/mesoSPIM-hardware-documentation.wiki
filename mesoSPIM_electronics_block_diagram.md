# mesoSPIM electronics: Block diagram

## Overview
![Waveform overview](images/block_diagram/mesoSPIM_block_diagram_V2_test2.svg)
Block diagram of the mesoSPIM electronics: The sCMOS camera, zoom servo, mechanical stages and filter wheel all have dedicated connections to the imaging computer (PC) whereas the waveform generation (ETL ramps, galvo signals, shutter control, and laser intensity control) is done via a National Instruments PCIe-1073 PXI chassis.
