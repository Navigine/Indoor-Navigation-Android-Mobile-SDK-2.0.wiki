RoutePath class is used for storing the route path between the two points on the location.

Referenced from: [[Position|Class-Position]], [[RouteListener|Class-RouteListener]].

## Public methods

### Function getLength
```java
public float getLength()
```

Function returns the route length (in meters).

### Function getEvents
```java
public ArrayList<RouteEvent> getEvents()
```

Function returns the sequence of route events on the route path (see class [[RouteEvent|class-RouteEvent]]).

### Function getPoints
```java
public ArrayList<LocationPoint> getPoints()
```

Function returns the sequence of points composing the path (see class [[LocationPoint|class-LocationPoint]]).