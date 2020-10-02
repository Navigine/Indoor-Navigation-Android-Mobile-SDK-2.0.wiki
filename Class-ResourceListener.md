Class ResourceListener provides a callback to be invoked when
[[ResourceManager|Class-ResourceManager]] updates the sensors and signals data. The callback is
invoked in the UI thread.

Referenced from: [[ResourceManager|Class-ResourceManager]], [[SensorMeasurement|Class-SensorMeasurement]], [[SignalMeasurement|Class-SignalMeasurement]].

```java
public class ResourceListener
{
  public abstract void onSensorMeasurementDetected(HashMap<SensorType, SensorMeasurement> sensors);
  public abstract void onSignalMeasurementDetected(HashMap<String, SignalMeasurement> signals);
}
```