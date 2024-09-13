See Theia's application note [AN004](https://www.theiatech.com/lenses/calibrated-lenses/) for more information about back focal length compensation.  
# Calculate focus step correction
`BFLCorrection(self, FL:float, OD:float=1000000) -> int`

Back focal length correction factor. 
Whenever focus step is calculated, this function will calculate the correction value (in steps)
for the focus motor position at the current focal length. 
Tolerances in the lens to sensor position will cause an offset in the
focus motor step position. 
This function reads stored values from the global 'BFLCorrectionCoefs' to calculate the correction value.  
**input**  
- FL: focal length
- OD: (optional: infinity): object distance in meters

**return**
[focus step difference]

# Add a correction point
`addBFLCorrectionByFL(self, FL:float, focusStep:int, OD:float=1000000) -> list`

Store data points for BFL correction. 
With the lens set to an object distance and focal length, the calculated focus step is compared to the set best focus position.  The difference is added to the BFL correction factor list.  
Add a focus shift amount to the list and fit for focal length [[FL, focus shift], [...]]. 
If the zoom motor step position is known, use addBFLCorrectionByZoomStep() instead to get a more accurate result due to not needing to calculate zoom step from focal length.  

**input**
- FL: current focal length
- focusStep: focus step position for best focus
- OD: (optional: infinity): current object distance in meters

**return**  
[ [FL, step, OD],[...] ]  
Current set point BFL correction list 

# Add a correction point
`addBFLCorrectionByZoomStep(self, zoomStep:int, focusStep:int, OD:float=1000000) -> list:`

Store data points for BFL correction. 
With the lens set to an object distance and focal length, the calculated focus step is compared to the set best focus position.  The difference is added to the BFL correction factor list.  
Add a focus shift amount to the list and fit for focal length [[FL, focus shift], [...]]. 
        
NOTE: all points are used for fitting regardless of the object distance.  Make sure the saved points all have the same object distance.  
**input**
        - zoomStep: zoom motor step position
        - focusStep: focus step position for best focus
        - OD: (optional: infinity): current object distance in meters

**return**
        [[FL, step, OD],[...]]
        Current set point BFL correction list 

# Add a correction point by focus delta
`addBFLCorrectionDelta(self, FL:float, focusDelta:int, OD:float=1000000) -> list`

Store data points for BFL correction. 
With the lens set to an object distance and focal length, save the difference between predicted 
and measured best focus position.  The difference is added to the BFL correction factor list.  
Add a focus shift amount to the list and fit for focal length [ [FL, focus shift], [...] ]. 

**input**
- FL: current focal length
- focusDelta: focus step difference for best focus
- OD: (optional: infinity): current object distance in meters

**return**  
[ [FL, step, OD],[...] ]  
Current set point BFL correction list 

# Remove a correction point
`removeBFLCorrectionByIndex(self, idx:int) -> list`

Remove data points from the BFL correction list. 
Remove the data point based on list index.  

**input**
- idx: index number (0-based) to remove from the list

**return**  
[ [FL, step, OD],[...] ]  
Current set point BFL correction list 

