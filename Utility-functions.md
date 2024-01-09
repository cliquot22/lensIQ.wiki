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