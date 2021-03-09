A *service* in 1-Click is a specific provider of transportation services that a traveler might use to get to their destination. Types of services include fixed-route *transit*, demand-response *paratransit*, *taxi*, and *uber*. Services can be configured with information about them to display to users, as well as with availability rules determining which trip requests they show up in. Examples include schedules, service areas, accommodations, etc. Services can also be configured to book trips through 3rd-party booking software, such as RidePilot.

A service may belong to an umbrella [agency](https://github.com/camsys/oneclick-core/wiki/How-To:-Manage-Agencies), which determines which staff users have permissions to edit it.

***

It is not required to you manually enter fixed-route transit services into 1-Click.  OpenTripPlanner provides all the fixed route schedules.  However, if you want to show a logo or provide additional fare info for the service when it is displayed in 1-Click, you can link the 1-Click transit service to the transit service coming from OpenTripPlanner.  The

Transit services have 4 types of information that need to be entered, General Information, Comments, Transit Details, and Fare.

## General Info
General Info is where basic contact information and logos are loaded.  If the Service is managed by a specific agency, you can optionally assign your new transit service to that Agency.

## Comments
Whenever this service appears in a results for a trip plan, a description for the transit service will be displayed.  Be sure to enter descriptions for all the languages supported by 1-Click.

## Transit Details
The only piece of information needed here is the GTFS ID.  When OpenTripPlanner returns a transit trip, 1-Click will match the GTFS for that trip what is listed here, match it to a Transit Service, and then include Logos and additional Fare information if it is listed.

## Fares
1-Click can display a fare estimate for trips on this service.  There are 6 types of fares that 1-Click Supports. Select the one that best fits your service.
### Flat
Every trip made on the service has the same fare.  To use this type of service, simply enter the flat fare. 
![](https://github.com/camsys/oneclick-core/blob/master/Guide/FareFlat.png)
### Mileage
Each trip has a flat initial charge and then an additional charge for each mile. TO use this type of fare structure, enter the base fare and the mileage rate.
![](https://github.com/camsys/oneclick-core/blob/master/Guide/FareMileage.png)
### Zone Fares
Zone fares are fares where the specific locations that you travel determine the fare.  To use zone-based fares, create all the zones in the same way that you created coverage areas and then define the fares to travel between the zones.
In the example below, two zones are created. Zone A is Suffolk County, and Zone B is Norfolk County.  The cost to travel within Suffolk County is $5.  The cost to travel within Norfolk County is $7.  The cost to travel between the counties is $10.
![](https://github.com/camsys/oneclick-core/blob/master/Guide/FareZone.png)
### Taxi Fare Finder
[Taxi Fare Finder](https://www.taxifarefinder.com) is a service that provides taxi fare estimates using the Taxi Fare rules specific to individual cities. To use this type of fare, enter the city name supported by Taxi Fare Finder.  
![](https://github.com/camsys/oneclick-core/blob/master/Guide/FareTFF.png)
### Empty
If you select Empty, no fare will be shown for the service.
### URL
If you select URL, then instead of estimating the fare, a URL will be displayed to the user. The user can click the URL and be taken to a page with full fare information.
![](https://github.com/camsys/oneclick-core/blob/master/Guide/FareURL.png)

## Publish the Service
The final step is to publish the service.  The service will not appear in any results, until it is published.
