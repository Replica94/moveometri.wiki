# Trip activity
## Content

* [About](#about)
* [How it works](#how-it-works)
* [Technologies](#required-technologies)
* [Links](#links)

## About

Uses geolocation and shows the information.
Calculates time from the start to finish and estimates the distance traveled from start to finish by collecting location data to a list.

## UML

![Trip activity UML](https://github.com/Replica94/moveometri/blob/master/TripUML.jpg?raw=true)

## How it works

When the trip activity is run.
* Takes up the starting time.
* Marks up the position on the map.

When a trip is running.
* Save user position.

When trip ends.
* Calculate the duration of the trip.
* Marks up the position on the map.
* Calculate travel distance using saved geolocation positions when the trip ends.

## Required technologies

Google Play Services [Setup guide](https://developers.google.com/android/guides/setup).

### Dependencies

Requires Google Play services SDK. Download it in Android Studio.

Add following lines in AndroidManifest.xml
```android
<application>
    ...
    <meta-data
    android:name="com.google.android.gms.version"
    android:value="@integer/google_play_services_version" />
    <meta-data
        android:name="com.google.android.geo.API_KEY"
        android:value="YOUR_API_KEY"/>

    ...
</application>
```

Add permission to use API
```android
<manifest>
<uses-permission
    android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="18" />
    
</manifest>
```

Add following dependencies to build.graddle file.
Using following google play services:
* Location
    * Get the location of the user when the timer runs.
* Maps
    * Show map when the timer runs.
    * Adds a marker for the start and end position.
    * Polyline is drawn when the user travels during timer run.

```android
apply plugin: 'com.android.application'
    ...

    dependencies {
        compile 'com.google.android.gms:play-services:11.4.2'
        compile 'com.google.android.gms:play-services-location:11.4.2'
        compile 'com.google.android.gms:play-services-maps:11.4.2'
    }

```

### Links

* [Setting up Google Play Service](https://developers.google.com/android/guides/setup)
* [Google Developer Console](https://console.developers.google.com/)
* [Configure Google Maps](https://developers.google.com/maps/documentation/android-api/config)
* [Google Maps with Marker](https://developers.google.com/maps/documentation/android-api/map-with-marker)
* [Google Maps Location](https://developers.google.com/maps/documentation/android-api/location)
* [Google Maps custom Markers](https://developers.google.com/maps/documentation/android-api/marker)
* [Google Maps Shapes - Polyline](https://developers.google.com/maps/documentation/android-api/shapes)