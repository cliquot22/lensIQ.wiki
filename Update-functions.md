After the motor step number has been changed, call the appropriate function from this list to update the associated engineering unit values.  
# Update after zoom move
`updateAfterZoom(self, zoomStep)`

Update after zoom.  
After changing the zoom motor step number, update (recalculate if neccessary) the new
values for focal length, F/# and numeric aperture, field of view, 
and depth of focus.  Store the updated data in engValues.  
There is limited error checking.  

**input**
- zoomStep: zoom step number

**return**
[none]

# Update after focus move
`updateAfterFocus(self, focusStep:int, updateOD:bool=True)`

Update after focus. 
After changing the focus step number, update the new values for engineering units. The object distance, 
field of view, and depth of focus are updated.  Store the updated data in the engValues.  
There is limited error checking. 

**input**
- focusStep: focus step number
- updateOD (optional: True): recalculate the object distance from the new focus step and save

**return**
[none]

# Update after object distance change
`updateAfterODChange(self, OD:float)`

Update after object distance change. 
After changing the object distance, update the new values for engineering units.  The user requested
object distance is stored as is without recalculating it based on the focus step.  At long distances
one step change in focus can have a very large change in object distance.  
The field of view, and depth of focus are updated.  Store the updated data in the engValues.  
There is limited error checking. 

**input**
- OD: object distance (in user units)

**return**
[none]

# Update after iris move
`updateAfterIris(self, irisStep:int)`

Update after iris move.  
Update the engineering unit values after a change in lens aperture step.  F/#, numeric aperture, 
and depth of focus are udpated.   Store the udpated data in the engValues.  
There is limited error checking. 

**input**
- irisStep: the iris step number

**return**
[none]

