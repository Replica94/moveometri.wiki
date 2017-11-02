
# Overall application structure

Application is divided into 5 components:

## Measuring a new trip

**Requirements**

- Generate new Trip records based on data collected via GPS, timers,
	user interaction and other methods
- Send new Trip records to the Trip storage interface

## Displaying and manipulating trip history 

**Requirements**

- Fetch Trips from the Trip storage interface
- Display previously recorded trips in a convenient user friendly format
	- Possibly sort and filter
- Provide means of deleting trips
	- Communicate deletion requests to the Trip storage interface

## Trip storage interface

**Requirements**

- Store Trip records in the local database
- Provide basic CRUD interface for the stored trips
- Authenticate with the external database
	- Synchronize local database and external database

## External database connection

**Requirements**

- Provide means of communication with an external database


## General user interface 

**Requirements**

- Allow basic user interaction within the application
- Provide an user interface for measuring a new trip
- Provide an user interface for displaying and manipulating trip history
- Provide an user interface for login and registration to the external
	database
- Provide an settings menu for user to adjust their settings
    - User should be able to adjust preferred Trip categories 

# Trip record

A single Trip record consists of the following fields:

- category : String
    - The user defined category for the trip
- timeStamp : TimeStamp
    - Begin time point of the trip
- duration : Time
    - Duration of the trip
- distance : Number
    - Distance of the trip in meters
- id : Integer
    - Unique identifier for the trip
    - Used to uniquely identify the trip within the application

The unique identifier for the Trip record is used for CRUD operations within the application.
Local database <-> External database connection may use other methods of uniquely identifying 
Trip records (such as checksums or the timeStamp).

# Diagram

[[images/appstruct.png]]