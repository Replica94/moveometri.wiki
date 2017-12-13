# Trip activity
## Content

* [About](#about)
* [How it works](#how-it-works)
* [Technologies](#required-technologies)
* [Resilt](#result)
* [Links](#links)

## About

Trip activity is an activity to time the trip in MoveoMetri app.
It uses time and current location to calculate the information about how long trip was timed, how far was traveled and show the travel route on the map.

## UML

Changes: Timer -> StopTimer -> TravelTimer. TripTimer class wasn't required.
![Trip activity UML](https://github.com/Replica94/moveometri/blob/master/TripUML.jpg?raw=true)

## How it works

When the trip activity is run.
* Takes up the starting time.
* Marks up the position on the map.
* Draws line of the route user is traveling.

When a trip is running.
* Save and update user position.

When trip ends.
* Calculate the duration of the trip.
* Marks up the current position on the map.
* Calculate traveled distance using saved path positions when the trip ends.

## Required technologies

- Google Play Services [Setup guide](https://developers.google.com/android/guides/setup).

### Dependencies

Requires Google Play services SDK. Download it in Android Studio.

Add following lines in AndroidManifest.xml
```android
<application>
    ...

    <!--Using this service version-->
    <meta-data
        android:name="com.google.android.service.version"
        android:value="46"/>

    <!--Google maps API key, the studios SHA1 key is required to be attached in [here](https://console.developers.google.com/apis/) to view and get new maps-->
    <meta-data
        android:name="com.google.android.geo.API_KEY"
        android:value="YOUR_API_KEY"/>

    ...
</application>
```

Add permission to use API
```android
<manifest>

    <!--Location permissions-->
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />

    <!--Internet access and Map permissions-->
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />

    <!--Map show in this OpenGL version-->
    <uses-feature
        android:glEsVersion="0x00020000"
        android:required="true"/>
    
</manifest>
```

Add following dependencies to build.graddle file.
Using following google play services:
* Maps
    * Show map when the timer runs.
    * Adds a marker for the start and end position.
    * Polyline is drawn when the user travels during timer run.

```android
apply plugin: 'com.android.application'
    ...

    dependencies {
        compile 'com.google.android.gms:play-services:11.4.2'
        compile 'com.google.android.gms:play-services-maps:11.4.2'
    }

```

## Result

### Timers

StopTimer difficulties:
- To get proper time we used System.getCurrentTimeMills() and saved it in new Date. Tried different kinds of calss calenderies, but they didn't give the right time.
- Tried to save times in a HashMap as it had a key and value. Little did I know that it overwrites Objects with the same key and so moved to own TripEntry class and normal list to do this functionality.
- Listed times and locations in one same list using TripEntry. TripEntry contains two values (String and Object, which can be anything).
- To save the information we used String tags, "D" for dates, "P" for pauses and "L" for locations, and Object which takes any value in it and used a cast to use it again in the right type.

Making TravelTimer there was some difficulties and changes to the plans when making the functionality.
- Instead of using Google Services Location API, we used android built in location updates and implemented new LocationListener to tell when there is changes to the current location.
- UML design was almost accurate. Instead of making TravelTimer and then combining it to the TripTimer we just inherited the StopTimer class and added the functionality there.

### Activity

Creating activity was a simple process, but there was still some trouble, but it was a lot simpler

Shared the collected trip information through different activities using intents.

## Links

* [Setting up Google Play Service](https://developers.google.com/android/guides/setup)
* [Google Developer Console](https://console.developers.google.com/)
* [Configure Google Maps](https://developers.google.com/maps/documentation/android-api/config)
* [Google Maps with Marker](https://developers.google.com/maps/documentation/android-api/map-with-marker)
* [Google Maps Location](https://developers.google.com/maps/documentation/android-api/location)
* [Google Maps custom Markers](https://developers.google.com/maps/documentation/android-api/marker)
* [Google Maps Shapes - Polyline](https://developers.google.com/maps/documentation/android-api/shapes)
* [Android LocationManager vs Google Play Services](https://stackoverflow.com/questions/33022662/android-locationmanager-vs-google-play-services)