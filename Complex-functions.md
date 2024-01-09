# Angle of view
`calcAOV(self, sensorWd:float, FL:float, saveAOV:bool=True) -> Tuple[float, str]`

Calculate angle of view (full angle). 

**input**
- sensorWd: width of sensor for horizontal AOV
- FL: focal length
- saveAOV (optional: True): save the calculated AOV to the data structure

**return**  
[  
full angle of view (deg),   
note  
]  
'note' string value can be: ['OK' | 'no cal data']

# Field of view
`calcFOV(self, sensorWd:float, FL:float, OD:float=1000000) -> Tuple[float, str]`

Calculate the full field of view width (in meters).

**input**
- sensorWd: width of sensor for horizontal FOV
- FL: focal length
- OD (optional, infinity): object distance

**return**  
[  
full field of view (m),   
note  
]  
'note' string value can be: ['OK' | 'no cal data']

# Depth of field
`calcDOF(self, irisStep:int, FL:float, OD:float=1000000) -> Tuple[float, str, float, float]`

Calcualte the minimum and maximum object distances.  The difference is the depth of field.
All 3 values are returned because minimum object distance is probably the most useful.  

**input**
- irisStep: iris motor step position
- FL: focal length
- OD (optional: infinity): object distance

**return**  
[  
depth of field,  
note,  
minimum object distance,  
maximum object distance  
]  
'note' string value can be: ['OK' | 'no cal data']

