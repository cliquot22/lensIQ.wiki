# Calculate angle of view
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
'note' string value can be: ['OK', 'no cal data']
