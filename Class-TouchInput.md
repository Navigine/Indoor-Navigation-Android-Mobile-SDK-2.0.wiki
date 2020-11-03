TouchInput class is used for interacting with user's gestures and touches to the LocationView.

Referenced from: [[LocationView|Class-LocationView]].

## Gestures enum elements

- **TAP** - single tap on the screen;
- **DOUBLE_TAP** - double tap on the screen;
- **LONG_PRESS** - long press on the screen;
- **PAN** - scrolling on the screen;
- **SCALE** - zooming in and out on the screen.

## Public methods

### Function setGestureEnabled
```java
public void setGestureEnabled(Gestures gesture)
```

Function is used for enabling gesture.

##### Parameters
 * `gesture` — Gestures enum element.

### Function setGestureDisabled
```java
public void setGestureDisabled(Gestures gesture)
```

Function is used for disabling gesture.

##### Parameters
 * `gesture` — Gestures enum element.

### Function isGestureEnabled
```java
public boolean isGestureEnabled(TouchInput.Gestures g)
```

Function returns true if gesture is enabled.

##### Parameters
 * `gesture` — Gestures enum element.

### Function setAllGesturesEnabled
```java
public void setAllGesturesEnabled()
```

Function sets all the gestures enabled.

### Function setAllGesturesDisabled
```java
public void setAllGesturesDisabled()
```

Function sets all the gestures disabled.

### Function setTapResponder
```java
public void setTapResponder(TouchInput.TapResponder responder)
```

Function is used for setting your custom released [[TouchInput.TapResponder|interface-TapResponder]] interface.

##### Parameters
 * `responder` — [[TouchInput.TapResponder|interface-TapResponder]] interface release.

### Function setDoubleTapResponder
```java
public void setDoubleTapResponder(TouchInput.DoubleTapResponder responder)
```

Function is used for setting your custom released [[TouchInput.DoubleTapResponder|interface-DoubleTapResponder]] interface.

##### Parameters
 * `responder` — [[TouchInput.DoubleTapResponder|interface-DoubleTapResponder]] interface release.

### Function setLongPressResponder
```java
public void setLongPressResponder(TouchInput.LongPressResponder responder)
```

Function is used for setting your custom released [[TouchInput.LongPressResponder|interface-LongPressResponder]] interface.

##### Parameters
 * `responder` — [[TouchInput.LongPressResponder|interface-LongPressResponder]] interface release.

### Function setPanResponder
```java
public void setPanResponder(TouchInput.PanResponder responder)
```

Function is used for setting your custom released [[TouchInput.PanResponder|interface-PanResponder]] interface.

##### Parameters
 * `responder` — [[TouchInput.PanResponder|interface-PanResponder]] interface release.

### Function setScaleResponder
```java
public void setScaleResponder(TouchInput.ScaleResponder responder)
```

Function is used for setting your custom released [[TouchInput.ScaleResponder|interface-ScaleResponder]] interface.

##### Parameters
 * `responder` — [[TouchInput.ScaleResponder|interface-ScaleResponder]] interface release.

### Function setSimultaneousDetectionEnabled
```java
public void setSimultaneousDetectionEnabled(TouchInput.Gestures first, TouchInput.Gestures second)
```

Function is used for enabling simultaneous detection of two gestures. For example pan and scale.

##### Parameters
 * `first` — Gestures enum element.
 * `second` — Gestures enum element.

### Function setSimultaneousDetectionDisabled
```java
public void setSimultaneousDetectionDisabled(TouchInput.Gestures first, TouchInput.Gestures second)
```

Function is used for disabling simultaneous detection of two gestures. For example pan and scale.

##### Parameters
 * `first` — Gestures enum element.
 * `second` — Gestures enum element.

### Function isSimultaneousDetectionAllowed
```java
public void isSimultaneousDetectionAllowed(TouchInput.Gestures first, TouchInput.Gestures second)
```

Function is used for checking that simultaneous detection of two gestures allowed. For example pan and scale.

##### Parameters
 * `first` — Gestures enum element.
 * `second` — Gestures enum element.