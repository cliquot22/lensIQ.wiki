# Zoom motor step to focal length
`zoomStep2FL(self, zoomStep:int) -> Tuple[float, str, float, float]`

Calculate the focal length from zoom step number. 
If the calculated focal length is outside the min/max range the value may not be accurate due to curve
fitting extrapolation.  The returned note string will indicate min/max limits are exceeded.
'FLMin' and 'FLMax' are read from the calibration data file or default calibration data.  They are not calculated.

**input**
- zoomStep: zoom motor step number

**return**
[  
calculated focal length,  
note,  
FL Min,  
FL Max  
]  
'note' string value can be: ['OK' | 'no cal data' | 'FL min' | 'FL max']  

# Focus motor step to object distance
`focusStep2OD(self, focusStep:int, zoomStep:int, BFL:int=0) -> Tuple[float, str, float, float]`

Calculate the object distance from the focus step.  
If the calculated OD is not close to the nomial range, return out of bounds errors or else
calculate the value and validate for out of bounds errors (this method should avoid curve fitting anomnolies)
if the min/max limits are exceeded the OD reported may not be accurate.  The returned note string will
indicate a min/max OD exceeded error.
'ODmin' is read from the calibration data file or default calibration data.  It is not calculated.

**input**
- focusStep: focus motor step number
- zoomStep: zoom motor step number
- BFL (optional: 0): back focus correction in focus steps

**return**  
[  
calculated object distance,  
note,  
OD min,  
OD max  
]  
'note' string value can be: ['OK' | 'no cal data' | 'OD min' | 'OD max']

# Iris motor step to numeric aperture
`irisStep2NA(self, irisStep:int, FL:float, rangeLimit:bool=True) -> Tuple[float, str, float, float]`

Calculate the numeric aperture from iris motor step. 
If the calculated numeric aperture (NA) is outside the range, return the calculated value but set the note error
to indicate min/max exceeded. 

**input**
- irisStep: iris motor step number
- FL: focal length
- rangeLimit (optional: True): limit the calcuated value to the range

**return**  
[  
NA,  
note,  
NAMin,  
NAMax  
]  
'note' string value can be: ['OK' | 'no cal data' | 'NA max' | 'NA min']

# Iris motor step to F/#
`irisStep2FNum(self, irisStep:int, FL:float, returnNA:bool=False) -> Tuple[float, str, float, float]`

Calculate the F/# from the iris motor step.  
Calculations are propogated using numeric aperture to avoid division by zero so this
function calculates NA first and inverts the results. 

**input**
- irisStep: iris motor step number
- FL: focal length

**return**  
[  
FNum,  
note,  
FNumMin,  
FNumMax  
]  
'note' string value can be: ['OK' | 'no cal data' | 'NA max' | 'NA min']

