
# Overall application structure

Application is divided into 5 components:

## Measuring a new trip

**Requirements**

- Generate new Trip records based on data collected via GPS, timers,
	user interaction and other methods
- Send new Trip records to local trip database

## Displaying and manipulating trip history 

**Requirements**

- Fetch Trips from local trip database
- Display previously recorded trips in a convenient user friendly format
	- Possibly sort and filter
- Provide means of deleting trips
	- Communicate deletion requests to the local trip database

## Local trip database

**Requirements**

- Store Trip records in the local storage
- Provide basic CRUD interface for the stored trips
- Authenticate with the external database
	- Synchronize Trips to external database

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

# Diagram

[[images/appstruct.png]]