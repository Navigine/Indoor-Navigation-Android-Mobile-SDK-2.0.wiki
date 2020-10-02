Class LocationListener provides a callback to be invoked when [[LocationManager class|Class-LocationManager]] downloads the location from server or load it from the storage. The callback is invoked in the UI thread.

Referenced from: [[LocationManager|Class-LocationManager]].

```java
public class LocationListener
{
  public void onLocationLoaded(Location location);
  public void onUploadProgress(int received, int total);
  public void onLocationFailed(Error error);
}
```

