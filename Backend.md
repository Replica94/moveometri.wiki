# Backend & Databases

The application has an internal database and a possible connection
to an external database. If the user does not log in to the external database,
the local database will stay in an userless state. If the user logs in or
registers an account to the external database, the data is automatically
synchronized to their account.

## Multiple account behaviour

The application is intended to be used as a single account per local device.

If the user has synchronized the database fully to account A and they wish
to login with account B, the switch is trivial: all local data is removed
and the external database is queried for the records for account B.

However if the user logs into account B with unsynchronized data (associated
with account A), a warning message with a prompt is displayed:

- Synchronize to new account: the local records that have been synchronized
	to account A will be removed from the local database. All other
	unsynchronized records will be uploaded to account B.
- Cancel: back out

If the user has no account registered and they log in to a new account, the 
above sequence takes place as well. However, if the new account they log in
is completely empty (such as a newly registered account), an automatic
synchronization will take place.

# Database design

Simple relational database suffices for both local and external database.
The local database will be provided to the application via direct interfaces
and an Android ContentProvider, unless further research into the subject gives
reasons against it.

## Local database

Local database stores the following fields:

- currentAccount : Integer
	- Account ID that the current local database belongs to. 0 if no account
		is specified.
- lastSynchronization : TimeStamp
	- last time of synchronization
- trips : Trip[]
	- list of trip records


The trip record follows the usual form specified in other parts of the
application but also includes a few special fields:

- category : String
- timeStamp : TimeStamp
- duration : Number
- distance : Number
- id : Integer
- synchronized : Integer
	- Account this trip is synchronized to. 0 if no account. Valid value must
		equal to currentAccount
- extId : Integer
	- Unique identifier used by the external relational database

## External database

External database must be more sophisticated as it will be including
information for multiple users. This warrants much more security in both 
database design and connection methods.

The actual implementation of the connection methods and the database will be
a subject to further research. Possible candidate is a REST api backed with
MySQL database.

### Database tables

**Account**

- id : Integer
	- Unique identifier. Always greater than zero
- name : String
	- Account name.
	- Alphanumeric character sequence with spaces and underscores:
		- No more than two consencutive spaces
		- May not end or start with a space
	- Case insensitive
- passwordHash : String
	- Hashed password in Base64
- passwordSalt : String
	- Password salt in Base64
- lastModification : TimeStamp
	- Time stamp of last modification to the Trip records

Password hashing algorithm is a subject to research. Possible candidate is
SHA-512.

**Trip**

- id : Integer
	- Unique identifier within the database.
- category : String
- timeStamp : TimeStamp
- duration : Number
- distance : Number
- synchronizationTime : TimeStamp
	- Upload time stamp
- accountId : Integer
	- The account this trip belongs to


# Communication behaviour

It is possible to implement communication with the ContentProvider. However
the intra-application communication will likely occur via direct interfaces.

The application-server communication goes through the local Trip storage
interface. The storage interface receives transactions from the application
(Add or remove records). The local storage interface should handle automatic
synchronization with the external database, when the user has logged in. The
local storage interface must provide means of forwarding login / logout
requests to the server.

## Synchronization

The local Trip storage interface must include methods and logic to correctly
synchronize between the local database and the external database. The
synchronization should be automatic when the user logs in.

**Pulling the database**

1. Application connects to the external database
2. Application queries the external database for lastModification date
3. Application compares the lastModification time stamp to lastSynchronization
	- If lastSynchronization has occurred after lastModification, no sync
	is necessary
	- Otherwise query the database for new elements
