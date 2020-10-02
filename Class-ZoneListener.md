Class ZoneListener provides a callback to be invoked when [[ZoneManager|Class-ZoneManager]] detects entering/leaving zone events. The callback is invoked in the UI thread.

Referenced from: [[ZoneManager|Class-ZoneManager]], [[Zone|Class-Zone]].

```java
public interface ZoneListener
{
  public void onEnterZone(Zone z);
  public void onLeaveZone(Zone z);
}
```
