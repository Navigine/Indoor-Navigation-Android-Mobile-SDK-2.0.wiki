Class `LocationListListener ` provides a callback to be invoked when the list of locations will be downloaded from the server. The callback is invoked in the UI thread.

Referenced from: [[NavigineSdk|Class-NavigineSdk]].

```java
public class LocationListListener
{
  public abstract void onLocationListLoaded(HashMap<Integer, LocationInfo> idToLocationInfoMap);
  public abstract void onLocationListFailed(Error error);
}
```