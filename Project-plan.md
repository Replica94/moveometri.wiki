# Cover page
# Contents

* [Introduction](#introduction)
* [Objectives](#objectives)
* [Use cases](#use-cases)
* [Usage workflow](#usage-workflow)
* [Mockups](#mockups)
* [Object oriented programming](#oop)
* [UML](#uml)
* [Database plan](#database-planning)
* [Backend](#backend)
* [Workload](#workload)
* [Required objects](#required-objects)
* [Time plan](#time-plan)
* [Communication plan](#communication-plan)
* [Risk plan](#risk-plan)

# Introduction

Moveometri is an app that lets you measure the time and distance of a trip. These are then saved both locally and in an external database so the user can later pull up information about previous trips. This app can for example be used by people who have to travel a lot in their work using their own car and need to know their mileage for mileage allowance. This app can be used for example to easily look up your mileage over a specified amount of time. The app is mainly meant for personal use.

# Objectives

The objective of the app is to help users be able to keep track of their various activities like work trips.

# Use cases

![Use Case](https://github.com/Replica94/moveometri/blob/master/UseCase.png)

# Usage workflow

## Using app
Install app -> Start it -> Main screen.

## Add new trip timer
Main screen -> Start trip -> Choose category -> Start & view progress -> Stop & show results -> Return to main screen.
## Add new trip category
Main screen -> Start trip -> Choose category "Custom" and type name -> Start timer.

## View trip times
Main screen -> View history -> View all history -> Return to main screen.

## View trip times from category
Main screen -> View history -> View all history -> Select category to view -> Return to main screen.

## Creating user for app
Main screen -> Select Login from menu -> Register user -> User registered and then return to main screen.
Note, don't make it login automatically as the user might not remember the username and password instantly.

## Login to app to synchronize history with server
Main screen -> Select Login from a menu -> Login with user -> User logged in, return to the main screen -> All history is automatically synchronized with a server.

# Mockups

[Ninja mock mockup](https://ninjamock.com/s/T6WGFWx)

# OOP

See [general application structure plan](Application-Structure).

# UML

The actual project work may deviate from the he UML diagrams below if more
prudent or concise solutions arise, or if flaws in the designs are discovered.

**Database/backend interface plan**
[[images/TripDBUML.png]]

**Trip Activity UML plan**
![Trip activity UML](https://github.com/Replica94/moveometri/blob/master/TripUML.jpg?raw=true)

# Database planning & Backend

See [backend planning](Backend).

# Workload
## Required objects

### Android Interface.

* Page 1 - Main screen.
    * Menu - Burger menu.
        * Login -> Login & Register page.
        * Settings -> Settings page.
    * Start trip - Button -> Make trip page.
    * Go to history - Button -> History page.
* Page 2 - Login & Register.
    * Username - Input field.
    * Password - Input field.
    * Repeat password - Input field.
    * Login - Button -> Login and return main screen.
    * Register - Button -> Register user and return main screen.
* Page 3 - Make trip.
    * Category - Dropdown list <- Fetch data from local file or server.
    * Add category name - Input field.
    * Add category - Button.
    * Start - Button -> Show progress page.
* Page 4 - Show progress.
    * Show time - Text.
    * Show travel distance - Text.
    * Show travel route - Map & line.
    * Stop / return - Button
        -> Stops timer and button renames return.
        -> Return to main screen.
* Page 5 - History.
    * Show history graph - Graph.
    * Select category - Dropdown list <- Fetch data from local file or server.
    * Trips - List.
        * Trip - List item.
            * Date - Text.
            * Category - Text.
            * Travel distance - Text.
            * Time - Text.
    * Return - Button -> Return to main screen.

### Android Scripts

* Server handler.
    * Get data.
    * Input data.
    * Login user.
    * Logout user.
    * Register user.
    * Add new trip.
    * Add new category.
    * Get history.

* Trip handler.
    * Start trip.
        * Collect location and path information.
        * Show the information
            * Time and distance traveled.
            * Route traveled.
    * Stop trip.
        * Save the information.

# Time plan

## Week 44

- Project planning.
- General division of responsibilities for team members.

## Week 45

- Setting up the project
- Antti:
    - Local database & data providers
- Juha-Matti:
    - Investigating about required Trip Activity functionality to Trip activity [page](trip-activity)
- Santeri:
    - Main screen & settings page

## Week 46

- Antti:
    - Local database & data providers
- Juha-Matti:
    - Creating basic view for Trip activity and StopTimer class
- Santeri:
    - Main Screen & settings page. Start History page

## Week 47

- Antti:
    - Local database & data providers
    - Authentication interface
- Juha-Matti:
    - Adding map view and creating TravelTimer and TripTimer class
- Santeri:
    - History graph and list. Provide dummy data initially to test functionality.

## Week 48

- Final documentation
- Antti:
    - Server backend implementation
- Juha-Matti:
    - Finishing Trip activity and making sure it has planned functionality
- Santeri:
    - History synchronization (if possible)

## Week 49

- Project seminar preparations
- Final documentation
- Antti:
    - Server backend implementation
    - Application <-> Server communication & synchronization
- Juha-Matti:
    - Application testing.
- Santeri:
    - History synchronization

## Week 50

- Project seminar preparations
- Final documentation

We are counting our time usage for the project in [Time Table page](time-table).

## Communication plan

We are using Slack as a communication platform. We can also connect using whatsapp, steam, discord and email.

## Risk plan

Risk plan for our project. The severity tells how big the risk is the higher it is.

Risk severity is between 1 to 5.

| Risk id | Risk name | Risk severity | Solution |
|:---:|:---:|:---:|:---:|
| 0 | Communication with person fails | 4 | Use other communication to get in contact with the person |
| 1 | Project doesn't finish | 5 | Make sure to communicate in the week about what is done |
| n | Template | 0 | Solution |
