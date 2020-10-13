Class ResourceUploadListener provides a callback to be invoked when
[[ResourceManager|Class-ResourceManager]] will load or fail loading of the user file to the server. The callback is
invoked in the UI thread.

Referenced from: [[ResourceManager|Class-ResourceManager]].

```java
public class ResourceUploadListener
{
  public abstract void onUploaded();
  public abstract void onFailed(Error error);
}
```