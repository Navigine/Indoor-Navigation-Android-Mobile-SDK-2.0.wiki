Class ResourceListener provides a callback to be invoked when
[[ResourceManager|Class-ResourceManager]] will load or fail loading of the image. The callback is
invoked in the UI thread.

Referenced from: [[ResourceManager|Class-ResourceManager]], ].

```java
public class ResourceListener
{
  public abstract void onLoaded(String imageId, Image image);
  public abstract void onFailed(String imageId, Error error);
}
```