SensorMeasurement class is used for notifying users about new scanned sensors through [[MeasurementListener|Class-MeasurementListener].

Referenced from: [[MeasurementManager|Class-MeasurementManager]], [[MeasurementListener|Class-MeasurementListener]].

## Public methods

### Function getType
```java
public SignalType getType()
```

Function returns the type of sensor.

##### Return value
Type of the sensor, which equal to one of the next enum elements: 
- **ACCELEROMETER**
- **MAGNETOMETER**
- **GYROSCOPE**
- **BAROMETER**
- **LOCATION**
- **ORIENTATION**

### Function getValues
```java
public Vector3d getValues()
```

Function returns the values of sensor as vector with 3 params.
