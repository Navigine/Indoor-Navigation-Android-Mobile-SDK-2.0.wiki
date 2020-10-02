Class MeasurementListener provides a callback to be invoked when
[[MeasurementManager |Class-MeasurementManager]] updates the sensors and signals data. The callback is
invoked in the UI thread.

Referenced from: [[MeasurementManager|Class-MeasurementManager]], [[SensorMeasurement|Class-SensorMeasurement]], [[SignalMeasurement|Class-SignalMeasurement]].

```java
public class MeasurementListener
{
  public abstract void onSensorMeasurementDetected(HashMap<SensorType, SensorMeasurement> sensors);
  public abstract void onSignalMeasurementDetected(HashMap<String, SignalMeasurement> signals);
}
```