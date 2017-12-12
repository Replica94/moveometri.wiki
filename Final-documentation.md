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