# OneClickCore Admin User's Guide



## Pages

### Accommodations, Eligibilities, and Purposes
[Accommodations, Eligibilities, and Purposes](https://github.com/camsys/oneclick-core/wiki/How-To:-Manage-Eligibilities,-Accommodations,-and-Purposes) are the shared database of accommodations that services can provide (e.g., wheelchair accessibility), eligibilities that services can require (e.g., minimum age), and trip purposes that services support (e.g., medical trips, grocery trips, etc.)
### Agencies

### Alerts
TODO

### Configuration
The [Configuration](https://github.com/camsys/oneclick-core/wiki/How-To:-Manage-Configuration) page is where basic settings are controlled.  These should rarely be adjusted. 

### Feedback
The [Feedback](https://github.com/camsys/oneclick-core/wiki/How-To:-Manage-Feedback) page is where customer feedback is received and replied to.

### Geography 
The [Geography](https://github.com/camsys/oneclick-core/wiki/How-To:--Manage-Geographies) page is where shape files are uploaded for counties, cities, zips, and custom zones.

### Landmarks
The [Landmarks](https://github.com/camsys/oneclick-core/wiki/How-To:-Manage-Landmarks) page is where custom geocoded locations are stored. 

### Reports
TODO

### Services
The Service page is the most important page in the application. This is where all the individual services are created and managed.  This includes [paratransit](https://github.com/camsys/oneclick-core/wiki/How-To:-Create-a-Paratransit-Service), [Uber](https://github.com/camsys/oneclick-core/wiki/How-To:-Create-an-Uber-Service), [taxi](https://github.com/camsys/oneclick-core/wiki/How-To:-Create-a-Taxi-Service), and [transit](https://github.com/camsys/oneclick-core/wiki/How-To:-Create-a-Transit-Service) services.

### Translations
### Staff and Travelers


## Definitions

### Service

A *service* in OCC is a specific provider of transportation services that a traveler might use to get to their destination. Types of services include fixed-route *transit*, demand-response *paratransit*, *taxi*, and *uber*. Services can be configured with information about them to display to users, as well as with availability rules determining which trip requests they show up in. Examples include schedules, service areas, accommodations, etc. Services can also be configured to book trips through 3rd-party booking software, such as RidePilot.

A service may belong to an umbrella agency, which determines which staff users have permissions to edit it.

### Agency

An *agency* in OCC is a general-purpose placeholder for an organization. It can be configured to store some basic information about the agency (url, logo, etc.). More importantly though, agencies are useful for setting the roles of staff users. Staff permissions are scoped by agency; a staff user can only update users or services related to their own agency.

Two types of agencies are currently supported in OCC: *partner agencies* and *transportation agencies*. 

**Partner agencies** are non-transportation-related agencies that might partner with an OCC client. Partner staff can view all user feedback and reports in the system, regardless of which agency they're associated with.

**Transportation agencies** are umbrella agencies encompassing multiple transportation services. Staff for a transportation agency can edit all services associated with that agency, but can only view feedback related to those services, and cannot view any reports.


### Trip

### Itinerary

### User