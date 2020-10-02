Class PositionListener provides a callback to be invoked when
[[NavigationManager|Class-NavigationManager]] updates the position of the Android device. The callback is
invoked in the UI thread.

Referenced from: [[NavigationManager|Class-NavigationManager]], [[RouteManager|Class-RouteManager]].

```java
public class PositionListener
{
  public void onPositionUpdated(Position position);
  public void onPositionError(Error error);
}
```