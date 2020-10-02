Class InspectListener provides a callback to be invoked when the location will be changed or uploaded using [[InspectManager class|Class-InspectManager]]. The callback is invoked in the UI thread.

Referenced from: [[InspectManager|Class-InspectManager]].

```java
public class InspectListener
{
  public void onLocationUploaded();
  public void onUploadProgress(int uploaded, int total);
  public void onTransmitterChanged();
  public void onInspectError(Error error);
}
```
