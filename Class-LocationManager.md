LocationManager class is used for downloading and working with location.

Referenced from: [[NavigineSdk|Class-NavigineSdk]].

## Public methods

### Function addLocationListener
```java
public void addLocationListener(LocationListener locationListener)
```

Function is used for adding [[LocationListener|Class-LocationListener]] class element which will notify about newly downloaded and set location.

##### Parameters
 * `locationListener ` — [[LocationListener|Class-LocationListener]] class element.

### Function removeLocationListener
```java
public void removeLocationListener(LocationListener locationListListener)
```

Function is used for removing previously added [[LocationListener|Class-LocationListener]] class element.

##### Parameters
 * `locationListener ` — [[LocationListener|Class-LocationListener]] class element.

### Function setLocationId
```java
public void setLocationId(int locationId)
```

Function is used for setting current location, which will be downloaded from server or from storage, if it was downloaded before.

##### Parameters
 * `locationId ` — id of [[Location|Class-Location]] class element, which could be took from [[LocationInfo|Class-LocationInfo]].

### Function getLocation
```java
public int getLocationId()
```

Function is used for getting current location id.

##### Return value
Id of current set location.
