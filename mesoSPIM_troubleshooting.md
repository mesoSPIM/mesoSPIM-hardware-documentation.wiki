# Troubleshooting a mesoSPIM setup

## :question: Lasers are on, but I see no light in either arm
Also: Laser is shining in both arms (two light-sheets simultaneusly)

**Possible reason:** ThorLabs shutter is turned off or in manual mode

:point_right: You need to set the ThorLabs shutter controllers to run on TTL input mode: after turning on the shutter controller, press and hold ENABLE butting for several seconds until the status LED blinks. Repeat this every time the shutter was turned off or the whole system was shut down, this is a common 'gotcha' point.


## Further possible problems
* [[Stage wobble of mesoSPIM V4|mesoSPIM_V4_stage_wobble]]
* [[Optical fibers need polishing|mesoSPIM_polishing_fibers]]
* [[Image stripes caused by the galvo|mesoSPIM_galvo_stripes]]
