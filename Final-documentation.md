# Contents

* [Overview](#overview)
* [UI](#ui)
* [Trip](#trip)
* [Database](#database)
* [Screenshots](#screenshots)
* [Self assessment](#self-assessment)

## Overview

Moveometri is an app that lets the user measure the time and distance of trip. The trips are first saved locally and can be synced to a cloud. Syncing can be done after logging in. The trip interface shows the users location on map and the time the trip has taken so far.

## UI

UI has changed from the original [mockup](https://ninjamock.com/s/T6WGFWx). The main screen now has the history and trip creation interface in it. Categories are now typed instead of choosing them from a menu.

## Trip

Trip is implemented using Android internal technologies and Google maps service. Trip consist of list of changes, timer, locations and map.

List is to save the timer changes using string and object pointers.

Timer has has methods Start, Pause and Stop and the only take up times when they are used. When Stop method is used, it will calculate the time and show the result. Time is taken from current device current time.

Locations are updated every 10 seconds and user has traveled more than 5 meters. Unlike at first about using Google Services Location API, we ended using Android built in LocationManager and LocationListener as it doesn't seem to have any payment requirements to get the location after some time. The location is updated using GPS.

When timer runs, you can use map to see your current location and path you are traveling.

## Database

The local database was implemented with Android SQLite database. This database is queried to provide the [TripStorageInterface](images/TripDBUML.png). The database engine provides a method to synchronize with the remote database asynchronously.

### Connection to the external database

The blocking HTTP(S) connections were implemented in a singleton class TripConnection. The class provides a synchronous, blocking interface to perform queries to the remote server. User credentials are passed to this class as well.

As mentioned above, the TripConnection class performed its operations in a synchronous fashion. To counteract this, AsyncTasks and other threading utilites should be used when calling its functions.

### Server Backend REST

Server REST Database is built using [vibe.d](https://vibed.org/) web application library for D programming language. Other web frameworks were considered as well, such as Node.js & express, but vibe.d was chosen because the backend developer merely wanted to learn a new web framework.

The features suggested in the [planning documentation](Backend) were mostly implemented, aside from a few exceptions: 

- Trip deletion works only for individual records
- Query parameters dateStart & dateEnd were not implemented in GET operation of trips

The database itself was not MySQL, but SQLite. The rationale behind this decision was to maintain simplicity and portability in testing the backend: the server backend doesn't have any dependencies other than dynamically loaded libraries.




## Screenshots

Main screen:

![](https://github.com/Replica94/moveometri/blob/master/Pictures/pic1.png)

Login page:

![](https://github.com/Replica94/moveometri/blob/master/Pictures/pic2.png)

Trip screen:

![](https://github.com/Replica94/moveometri/blob/master/Pictures/pic4.png)

## Self assessment

### Juha-Matti Kokkonen - H8672

Did okay, Timer, location and map works great. They were made later than presumed though.
Learned to use times, locations and permissions in Android application.
If I were to continue, I might add paths to local storage to view them later in the map, or save a screenshot of the screen to watch it later.
And maybe share the travel routes and current position with friends through the server.
3 would be sufficient grade.

### Santeri Taponen

Overall an okay project. Most things were made behind the original schedule and I did not use as much time making this project as I maybe should have.

### Antti Mäkelä

Most of the time I spent went to figuring out a way to get JSON HTTP communication working to the REST api and the server itself. As no libraries were used to facilitate client side REST communication I learned much of the Android HTTP Requests API. Designing the implementation of the backend before implementing it was worthwile. Learning how to use D programming language and vibe.d library were more tangential, but using a new framework is always worth the experience.