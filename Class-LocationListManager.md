LocationListManager class is used for downloading locations list from the server and providing it to the user.

Referenced from: [[NavigineSdk|Class-NavigineSdk]].

## Public methods

### Function addLocationListListener
```java
public abstract void addLocationListListener(LocationListListener listener);
```

Function is used for adding [[LocationListListener|Class-LocationListListener]] class element which will notify about newly downloaded location info list.

##### Parameters
 * `locationListListener ` — [[LocationListListener|Class-LocationListListener]] class element.


### Function removeLocationListListener
```java
public abstract void removeLocationListListener(LocationListListener listener);
```

Function is used for removing previously added [[LocationListListener|Class-LocationListListener]] class element.

##### Parameters
 * `locationListListener ` — [[LocationListListener|Class-LocationListListener]] class element.


### Function updateLocationList
```java
public abstract void updateLocationList();
```

The function is used to force update of the location info list


### Function getLocationList
```java
public abstract HashMap<Integer, LocationInfo> getLocationList();
```

The function is used to get current list of available locations info
