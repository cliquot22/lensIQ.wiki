# Class initialization
`__init__(self, debugLog:bool=False)`  
This sets up a few class variables.  

**input**
- debugLog (optional boolean: False): Set true to turn on the debug logging stream

**Class variables**
- COC (optional: 0.020): circle of confusion for calculating depth of field (in mm)
- sensorWd (optional: read from default data): image sensor width (in mm)
- lensConfiguration: see home page

# Read and validate calibration data file
A calibration data file needs to be loaded before any calculations can be done.  The data file must comply with Theia's JSON formatted -IQ and -CAL data files.  

`loadDataFile(self, fileName:str)`

Read the file contents and validate that the manufacturer key is present and is "Theia Technologies".

**input:**
- fileName: the JSON calibration data file path and name

**return:**
['OK' | 'no cal data']

# Load calibration data
Calibration data must be loaded.  A Theia formatted lens calibration file can be used.  For the calibration file, it must be loaded into a JSON object and then passed to this function.   

`loadData(self, calData) -> str`  

Validate that the calibration data set is okay.  This function also updates the maximum focus and zoom steps in 'lensConfiguration' and the 'sensorWd' class variable.  

**input**
- calData: the calibration data set (loaded from default data or calibrated data)

**return**
['OK' | 'no cal data']

# Circle of confusion
`loadCOC(self, COC) -> str`

Load a circle of confusion value to overwrite the default 0.020mm.
A value outside the reasonable range can be set.  The function will return a warning but not prevent it.

**input**
- COC: the circle of confusion (in mm)

**return**
['OK' | 'value warning']

# Sensor width
`loadSensorWidth(self, width:float, ratio:float=0) -> str`

Load the sensor width.  
If only one parameter is sent to the function it will be the sensor width (in mm).  
If 2 parameters are sent, the first will be the sensor diagonal (in mm) and the second the width to diagonal ratio.  
By default, the ratio is 0.8 for a 4x3 sensor.  

**input**
- width: sensor width or diagonal (in mm)
- ratio: (optional): the width to diagonal ratio

**return**
['OK']