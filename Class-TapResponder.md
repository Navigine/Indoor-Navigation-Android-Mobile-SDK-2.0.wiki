Interface TapResponder provides a callback to be invoked when the tap has been confirmed or cancelled.

Referenced from: [[TouchInput|Class-RouteManager]].

```java
public interface TapResponder {
    boolean onSingleTapUp(float x, float y);

    boolean onSingleTapConfirmed(float x, float y);
}
```