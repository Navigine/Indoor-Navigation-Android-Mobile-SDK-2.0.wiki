Class LocationEditListener provides a callback to be invoked when the location will be changed or uploaded using [[LocationEditManager class|Class-LocationEditManager]]. The callback is invoked in the UI thread.

Referenced from: [[LocationEditManager|Class-LocationEditManager]].

```java
public class LocationEditListener
{
  public void onLocationUploaded();
  public void onUploadProgress(int uploaded, int total);
  public void onLocationEditError(Error error);
}
```
