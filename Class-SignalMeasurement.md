SignalMeasurement class is used for notifying users about new scanned signals through [[MeasurementListener|Class-MeasurementListener].

Referenced from: [[MeasurementManager|Class-MeasurementManager]], [[MeasurementListener|Class-MeasurementListener]].

## Public methods

### Function getType
```java
public SignalType getType()
```

Function returns the type of signal.

##### Return value
Type of the signal, which equals to one of the next enum elements: 
- **WIFI**
- **BEACON**
- **BLUETOOTH**
- **EDDYSTONE**
- **WIFI_RTT**


### Function getId
```java
public String getId()
```

Function returns the id of the signal, like mac address for wifi, (uuid, major, minor) for beacon, etc.

### Function getRssi
```java
public float getRssi()
```

Function returns the rssi value of the signal.

### Function getDistance
```java
public float getDistance()
```

Function returns the distance to the signal.