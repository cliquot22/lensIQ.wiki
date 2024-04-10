# Focal length to zoom motor step
`FL2ZoomStep(self, FL:float) -> Tuple[int, str]`

Calculate the zoom step from the focal length. 
Keep the zoom step in the available range.

**input**
- FL: focal length

**return**  
[  
zoomStep,  
note  
]  
'note' string value can be: ['OK' | 'no cal data' | 'out of range-min' | 'out of range-max']

# Zoom motor step to focus motor step
`zoomStep2FocusStep(self, zoomStep:int, OD:float, BFL:int=0) -> Tuple[int, str]`

Calculate focus motor step from object distance and zoom step.  
The focus motor step number will be limited to the available range.
Maximum object distance input can be 1000000m (infinity).  Minimum object distance
can be 0 but focus motor step may not support this minimum.  Also, the focus/zoom
calculation can cause fitting errors outside the acceptable range.

**input**
- zoomStep: current zoom motor step position
- OD: object distance
- BFL (optional: 0): back focus step adjustment

**return**  
[  
focusStep,   
note  
]  
'note' string value can be: ['OK' | 'no cal data' | 'out of range-min' | 'out of range-max' | 'no OD set']

# Object distance to focus motor step
Using zoom motor step.   
`OD2FocusStep(self, OD:float, zoomStep:int, BFL:int=0) -> Tuple[int, str]`

(alternate syntax for zoomStep2FocusStep function).  
Calculate focus motor step from object distance and zoom step. 
The focus motor step number will be limited to the available range.
Maximum object distance input can be 1000000m (infinity).  Minimum object distance
can be 0 but focus motor step may not support this minimum.  Also, the focus/zoom
calculation can cause fitting errors outside the acceptable range.

**input**
- OD: object distance
- zoomStep: current zoom motor step position
- BFL (optional: 0): back focus step adjustment

**return**  
[  
focusStep,   
note  
]  
'note' string value can be: ['OK' | 'no cal data' | 'out of range-min' | 'out of range-max' | 'no OD set']

# Object distance to focus motor step
Using focal length.  
`ODFL2FocusStep(self, OD:float, FL:float, BFL:int=0) -> Tuple[int, str]`

Calculate object distance from focus motor step.
The focus motor step number will be limited to the available range.
Maximum object distance input can be 1000000m (infinity).  Minimum object distance
can be 0 but focus motor step may not support this minimum.  Also, the focus/zoom
calculation can cause fitting errors outside the acceptable range.

**input**
- OD: object distance
- FL: focal length
- BFL (optional: 0): back focus step adjustment

**return**  
[  
focusStep,  
note  
]  
'note' string value can be: ['OK' | 'no cal data' | 'out of range-min' | 'out of range-max']

# Numeric aperture to iris motor step
`NA2IrisStep(self, NA:float, FL:float) -> Tuple[int, str]`

Calculate iris step from numeric aperture.
If the numeric aperture is not supported for the current focal length, return the
min/max iris step position and the out of range error.

**input**
- NA: numeric aperture
- FL: current focal length

**return**  
[  
iris motor step,   
note  
]  
'note' string value can be: ['OK' | 'no cal data' | 'NA min' | 'NA max']

# F/# to iris motor step
`fNum2IrisStep(self, fNum:float, FL:float) -> Tuple[int, str]`

Calcualte the iris motor step from F/#.

**input**
- fNum: F/#
- FL: current focal length

**return**  
[  
iris motor step,   
note  
]  
'note' string value can be: ['OK' | 'no cal data' | 'NA min' | 'NA max']

# Angle of view to motor steps
`AOV2MotorSteps(self, AOV:float, sensorWd:float, OD:float=1000000, BFL:int=0) -> Tuple[int, int, float, str]`

Angle of view to motor steps
Calculate the zoom motor step that allows the input angle of view.  If the focal length range
doesn't support the FOV, return an out of range error.
Also calculate the focus motor step to keep the lens in focus.
If the object distance is not specified, use infinity. If OD < 0 or OD type is a string, do not calculate focus motor step position. 

**input**
- AOV: field of view in degrees
- sensorWd: image sensor width
- OD (optional: infinity): object distance
- BFL (optional: 0): back focal length adjustment for focus motor

**return**  
[  
focusStep,   
zoomStep,   
calculated focal length,   
note  
]  
'note' string value can be: ['OK' | 'no cal data' | 'out of range-min' | 'out of range-max' | 'OD value']

# Field of view to motor steps
`FOV2MotorSteps(self, FOV:float, IH:float, OD:float=1000000, BFL:int=0) -> Tuple[int, int, float, str]`

Field of view to motor steps. 
Calculate the zoom motor step that allows the field of view.  If the focal length
is out of range, return a range error but also the calculated focal length.
The zoom and focus motor steps won't exceed the limits.
If OD < 0 or OD type is a string, do not calculate focus motor step position.

**input**
- FOV: field of view in meters
- IH: image height (sensor width)
- OD (optional: infinity): object distance in meters
- BFL (optional: 0): back focus step adjustment

**return**  
[  
focusStep,   
zoomStep,   
calcualted FL,   
note  
]  
'note' string value can be: ['OK' | 'no cal data' | 'out of range-min' | 'out of range-max' | 'calculation error' | 'OD value']

