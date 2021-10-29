Class NavigineSdk contains a list of static functions for initializing library, and list of functions for getting access to the managers, each of which will provide different opportunities for working with SDK.

## Public Methods

### Function setUserHash
```java
public static void setUserHash(String userHash)
```

This function initialises the user hash value of NavigineSdk.

##### Parameters
 * `userHash` — user security key.

### Function setServer
```java
public static void setServer(String server)
```

This function initialises the server value of NavigineSdk.

##### Parameters
 * `serverUrl` — server URL (in the format `http[s]://host[:port]`, e.g. `"https://api.navigine.com"`).

### Function getInstance
```java
public static NavigineSdk getInstance()
```

This function initializes Navigation library and returns NavigineSdk instance.

##### Return value
NavigineSdk instance, which could be used for getting managers.

### Function getLocationListManager
```java
public static LocationListManager getLocationListManager()
```

This function returns the [[LocationListManager|Class-LocationListManager]] class instance.

##### Return value
LocationListManager instance, which could be used for working with the list of [[LocationInfos|Class-LocationInfo]].

### Function getLocationManager
```java
public static LocationManager getLocationManager()
```

This function returns the [[LocationManager|Class-LocationManager]] class instance.

##### Return value
LocationManager instance, which could be used for working with the [[Location|Class-Location]].

### Function getNavigationManager
```java
public static NavigationManager getNavigationManager(LocationManager locationManager)
```

This function returns the [[NavigationManager|Class-NavigationManager]] class instance.

##### Parameters
 * `locationManager ` — [[LocationManager|Class-LocationManager]] class instance.


##### Return value
NavigationManager instance, which could be used for working with the [[Position|Class-Position]].

### Function getRouteManager
```java
public static RouteManager getRouteManager(LocationManager locationManager, NavigationManager navigationManager)
```

This function returns the [[RouteManager|Class-RouteManager]] class instance.

##### Parameters
 * `locationManager ` — [[LocationManager|Class-LocationManager]] class instance.
 * `navigationManager ` — [[NavigationManager|Class-NavigationManager]] class instance.

##### Return value
RouteManager instance, which could be used for working making routes, setting target points. (See [[RoutePath class|Class-RoutePath]]).

### Function getZoneManager
```java
public static ZoneManager getZoneManager(LocationManager locationManager, NavigationManager navigationManager)
```

This function returns the [[ZoneManager|Class-ZoneManager]] class instance.

##### Parameters
 * `locationManager ` — [[LocationManager|Class-LocationManager]] class instance.
 * `navigationManager ` — [[NavigationManager|Class-NavigationManager]] class instance.

##### Return value
ZoneManager instance, which could be used for working with zones and detecting enter and leave events. (See [[Zone class|Class-Zone]]).

### Function getNotificationManager
```java
public static NotificationManager getNotificationManager(LocationManager locationManager)
```

This function returns the [[NotificationManager|Class-NotificationManager]] class instance.

##### Parameters
 * `locationManager ` — [[LocationManager|Class-LocationManager]] class instance.

##### Return value
NotificationManager instance, which could be used for working with notifications when detecting beacons. (See [[Notification class|Class-Notification]]).

### Function getMeasurementManager
```java
public static MeasurementManager getMeasurementManager()
```

This function returns the [[MeasurementManager|Class-MeasurementManager]] class instance.

##### Return value
MeasurementManager instance, which could be used for working with signals and sensors. (See [[SignalMeasurement|Class-SignalMeasurement]] and [[SensorMeasurement|Class-SensorMeasurement]] classes).

### Function getLocationEditManager
```java
public static LocationEditManager getLocationEditManager(LocationManager locationManager)
```

This function returns the [[LocationEditManager|Class-LocationEditManager]] class instance.

##### Parameters
 * `locationManager ` — [[LocationManager|Class-LocationManager]] class instance.

##### Return value
InspectManager instance, which could be used for modifying location and uploading changes to the server. (See [[Location class|Class-Location]]).

### Function getResourceManager
```java
public static ResourceManager getResourceManager(LocationManager locationManager)
```

This function returns the [[ResourceManager|Class-ResourceManager]] class instance.

##### Parameters
 * `locationManager ` — [[LocationManager|Class-LocationManager]] class instance.

##### Return value
ResourceManager instance, which could be used for working with images, uploading user files and events, working with log files.

## Usage example

Do not forget to set your User Hash and server before getting the instance of NavigineSdk, so it would be correctly initialised!

```java
...

  Navigine.initialize(context);
  NavigineSdk.setUserHash( /* Your User Hash*/ );
  NavigineSdk.setServer( /* Server Url */ );
  NavigineSdk mNavigineSdk = NavigineSdk.getInstance();
  
  LocationListManager mLocationListManager = mNavigineSdk.getLocationListManager();
  LocationManager     mLocationManager     = mNavigineSdk.getLocationManager();
  NavigationManager   mNavigationManager   = mNavigineSdk.getNavigationManager(mLocationManager);
  RouteManager        mRouteManager        = mNavigineSdk.getRouteManager(mLocationManager, mNavigationManager);
  MeasurementManager  mMeasurementManager  = mNavigineSdk.getMeasurementManager();
  ResourceManager     mResourceManager     = mNavigineSdk.getResourceManager(mLocationManager);

...
```