Interface ScaleResponder provides a callback to be invoked when the scale begins, continues and ends.

Referenced from: [[TouchInput|Class-TouchInput]].

```java
public interface ScaleResponder {
    boolean onScaleBegin();

    boolean onScale(float x, float y, float scale, float velocity);

    boolean onScaleEnd();
}
```