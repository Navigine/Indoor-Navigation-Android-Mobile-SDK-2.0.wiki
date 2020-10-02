Class NotificationListener provides a callback to be invoked when [[NotificationManager|Class-NotificationManager]] detects beacon with notification. The callback is invoked in the UI thread.

Referenced from: [[NotificationManager|Class-NotificationManager]].

```java
public class NotificationListener
{
  public void onNotificationLoaded(Notification notification);
  public void onNotificationFailed(Error error);
}
```
