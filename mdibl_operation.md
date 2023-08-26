# MDIBL mesoSPIM: Normal operation

## Changing objectives
* When selecting a different objective, the cuvette stage will move the cuvette to a safe position, the focus stage will drive
backwards to a position where the objective turret can be safely rotated. After rotating to the new objective position 

## Cuvette tip/tilt
* when ever the cuvette is exchanged, a different immersion medium is filled in, or after crashing a sample holder into the immersion cuvette, the tip/tilt of the cuvette has to be optimized
* while changing tip/tilt, refocus often
* usually, it is best to first optimize the cuvette tilt 
* 

## Minimizing haze (spherical aberration) using the cuvette stage 
* open the "Cuvette Window" (View -> Cuvette Window) in mesoSPIM control
* using the buttons, the cuvette window can be translated along the detection axis 
* any cuvette translation requires refocusing with the focus stage 
* 
* usually, it is best to translate the cuvette by a large amount (0.5 or 1 mm) and refocus to check which direction leads to an improvement in image quality 
* then, go back to the starting position and translate the cuvette in small increments (0.1 mm), refocus after each cuvette translation to find the optimium position
* using the button between the arrow keys, you can safe the cuvette position for the corresponding objective
* :warning: This position will only be saved while mesoSPIM-Control is running, you need to copy this value into the 
microscope configuration 
* to find past values, check the log file tab or check the log file 
