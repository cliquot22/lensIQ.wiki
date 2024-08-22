# Angle of view limits
`calcAOVLimits(self) -> Tuple[float, float, str]`

Calculate the AOV limits for the lens (minimum and maximum). AOV is related to focal length.  
'flMin' and 'flMax' are read from the calibration lens data or default calibration data.  

**input**
- none

**return**
[  
AOVMin,   
AOVMax,   
note  
]  
'note' string value can be: ['OK']

# Field of view limits
`calcAOVLimits(self) -> Tuple[float, float, str]`

Calculate the FOV limits for the lens (minimum and maximum). FOV is related to focal length and object distance.  
'flMin' and 'flMax' are read from the calibration lens data or default calibration data.  

**input**
- none

**return**
[  
FOVMin,   
FOVMax,   
note  
]  
'note' string value can be: ['OK']


# Numeric aperture to F/#
`NA2FNum(self, NA:float) -> float`

Calculate F/# from NA. 
Use the simple inversion formula.  

**input**
- NA: numeric aperture

**return**
[F/#]

# F/# to numeric aperture
`FNum2NA(self, fNum:float) -> float`

Calculate NA from F/#. 
Use the simple inversion formula.  

**input**
- F/#: numeric aperture

**return**
[numeric aperture]

# Field of view to angle of view
`FOV2AOV(self, FOV:float, OD:float=1000000) -> float`

Calcualte angle of view from field of view.

**input**
- FOV: field of view in meters
- OD (optional: infinity): object distance

**return** 
[angle of view]

