 Interface for a callback to receive the picked objects, triggered after a call to
LocationViewController [[pickMapObject(float, float)| https://github.com/Navigine/Indoor-Navigation-Android-Mobile-SDK-2.0/wiki/Class-LocationViewController#function-pickmapobjectat]].
 The listener is set with [[setPickListener| https://github.com/Navigine/Indoor-Navigation-Android-Mobile-SDK-2.0/wiki/Class-LocationViewController#function-setpicklistener]].
 The callback will be run on the main (UI) thread and return [[MapObjectPickResult|Class-MapObjectPickResult]]

Referenced from: [[LocationViewController|Class-LocationViewController]].

```java
public abstract class PickListener {
    public PickListener() {}
    public abstract void onMapObjectPickComplete(MapObjectPickResult res, Point point);
}
```
