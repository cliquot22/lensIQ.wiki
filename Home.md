# Theia Technologies lens IQ&trade;
[Theia Technologies](https://www.theiatech.com) offers a [MCR600 motor control board](https://www.theiatech.com/lenses/accessories/mcr/) for interfacing with Theia's motorized lenses.  This board controls focus, zoom, iris, and IRC filter motors.  It can be connected to a host computer by USB, UART, or I2C connection.  This lensIQ module allows the user to easily convert from engineering units (meters, degrees) to motor steps applicable to Theia's motorized lenses.  For sending these motor steps to the control board via the virtual com port, install the additional package TheiaMCR ([TheiaMCR on Github](https://github.com/cliquot22/TheiaMCR))

# Functions
There are several conversion and calculation functions available in the module.  
[[Initialization functions|Initialization functions]]  
[[Engineering units to motor step|Engineering functions]]  
[[Motor step to engineering units|Motor step functions]]  
[[Complex calculation functions|Complex functions]]  
[[Update functions|Update functions]]  
[[Back focal length correction|BFL functions]]  
[[Utility functions|Utility functions]]  

# Class variables
These variables are available.  
- COC (optional: 0.020): circle of confusion for calculating depth of field (in mm)
- sensorWd (optional: read from default data): image sensor width (in mm)
- sensorRatio (optional: 0.8) width to height ratio of image sensor
- engValues:  
    The `engValues` variable is where the results of calculations and motor step positions are stored.  It is a list with format:  
    ``` 
        {
            'tsLatest': (timestamp value), 
            (type): 
            {
                'value': (number), 
                'min': (number), 
                'max': (number), 
                'ts': (timestamp)
            }
        }
    ```  
    - 'tsLatest' is the integer id for the latest update after a calculation set.  Each configuration (see below) of the lens has a local 'ts' that can be compared to see if the configuration is potentially out of date.  The 'ts' value for the engineering units ('FOV', 'AOV', etc) should be equal or greater than the zoom, focus, or iris ('irisStep' etc) motor 'ts' value depending on which of these three motor step positions affect the engineering value.  
    - 'type' includes ['AOV', 'FOV', 'DOF', 'FL', 'OD', 'FNum', 'NA', 'zoomStep', 'focusStep', 'irisStep'].  Each type has 'value', 'min', 'max', and 'ts'.  'min' and 'max' may not always make sense (zoomStep for instance).  
    - Object distance type 'OD' can be string value 'NA (near)' or 'NA (far)' as well as float value of the set object distance. 
    - Depth of field types 'DOFMin' and 'DOFMax' are the minimum and maximum object distances that are in the depth of field. 
    - Types 'zoomStep', 'focusStep', and 'irisStep' are the current motor step positions.  These are used for the engineering unit calculations.  


# Class constants
Constant are available for error/result codes from the functions.  These are top-level class variables.  
- OK = 'OK'
- ERR_NO_CAL = 'no cal data'          # no calibration data loaded
- ERR_FL_MIN = 'FL min'               # minimum focal length exceeded
- ERR_FL_MAX = 'FL max'               # maximum focal length exceeded
- ERR_OD_MIN = 'OD min'               # minimum object distance exceeded
- ERR_OD_MAX = 'OD max'               # maximum object distance (1000000 (infinity)) exceeded
- ERR_OD_VALUE = 'OD value'           # OD not specified
- ERR_NA_MIN = 'NA min'               # minimum numerical aperture exceeded
- ERR_NA_MAX = 'NA max'               # maximum numerical aperture exceeded
- ERR_RANGE_MIN = 'out of range-min'  # out of allowable range
- ERR_RANGE_MAX = 'out of range-max'  # out of allowable range
- ERR_CALC = 'calculation error'      # calculation error (infinity or divide by zero or other)
- WARN_VALUE = 'value warning'        # warning if value seems extreme, possible unit conversion issue