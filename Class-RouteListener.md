Class RouteListener provides a callback to be invoked when [[RouteManager |Class-RouteManager]] updates the routes to the target point or from point to point. The callback is invoked in the UI thread.

Referenced from: [[RouteManager|Class-RouteManager]].

```java
public interface RouteListener
{
  public void onPathsUpdated(ArrayList<RoutePath> routePaths);
}
```