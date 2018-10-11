# API Documentation Table of Contents
1. [[Places|API-V1#i-places]]
1. [[Trips|API-V1#ii-trips]]
1. [[Users|API-V1#iii-users]]
1. [[Translations|API-V1#iv-translations]]
1. [[Feedback|API-V1#v-feedback]]

# General API Notes

## Format of URL

    <base_url>/api/v1/<object>/<method>

## Authentication

In order to make trip requests, save personal POIs and other actions that require a user to be logged in a X-User-Email and X-User-Token must be passed along with the request as a header. 

Example: 

    --header "X-User-Email: dedwards@camsys.com" --header "X-User-Token: vEUuxxx5zH9Z1wgZQ7PU"

If these headers are not provided, then it is assumed that a guest users is making the request.


## Places & POIs

The Google Place format is used to represent all places.

Relevant section of the API document is here: [https://developers.google.com/places/webservice/details#PlaceDetailsResults](https://developers.google.com/places/webservice/details#PlaceDetailsResults)


# API Calls

## I Places

### 1. Points of Interest Search

#### Description

Returns a list of named locations whose names match the supplied search term.  The semantics of the search (i.e. starts with, contains, wildcard, etc) are abstracted from the client.  Default max results limit is something sensible (10?).  If an authentication token is present in the request and includeUserPois = true, then search user’s POIs as well as global POIs, default is global only. 

#### URL

    GET /api/v1/places/search

#### Request

**Include the following Parameters in the url**	

* search_string _string_
* maxresults _int_
* includeUserPois _boolean_
* pageSize _int_
* resultsPerPage _int_

Note 1: Use a % sign for wildcards.  Otherwise an exact match will be required.  

Note 2: %25 is the URL code for the % sign.

**Example**

    http://oneclick-pa.herokuapp.com/api/v1/places/search?search_string=%25college%25

#### Results

**Success**

* an _array_ of locations, with the name attribute containing the POI name, and scope indicating global or user-defined.
* resultsPerPage _int_
* page _int_
* recordcount _int_ (count of all records matching criteria)

### 2. Recent Places

#### Description

Get the most recently used places for a logged in user. Defaults to 20 places, but you can specify a count of places to return.

#### URL

GET /api/v1/places/recent?count=20

#### Request

Include the following Parameters in the request header
* X-User-Token
* X-User-Email

You may include an optional count query parameter. If not included, will default to 20.

#### Results

An array of the most recent places, under the "places" key.

## II Trips

### 1. Plan

#### Description

Plan a trip, receiving back an array of possible itineraries and other associated information.

#### URL

    POST /api/v1/itineraries/plan
    POST /api/v1/trips

#### Simplified Plan Request

**Trip Attributes** (must be wrapped in a "trip" hash)
* origin_attributes _location_hash_ [REQUIRED] see below for details
* destination_attributes _location_hash_ [REQUIRED] see below for details
* arrive_by _boolean_ [OPTIONAL] defaults to false
* trip_time _iso8601 time_ [OPTIONAL] defaults to current date/time

**Other Attributes** (outside of the "trip" hash)
* mode _array_ [OPTIONAL] an array of strings, defaults to all modes. Accepts "paratransit", "transit", "taxi", "uber", "walk", "bicycle", "car".

**Location Hash Attributes**
* lat _float_ [REQUIRED]
* lng _float_ [REQUIRED]
* name _string_ [OPTIONAL]
* street_number _string_ [OPTIONAL]
* route _string_ [OPTIONAL]
* city _string_ [OPTIONAL]
* state _string_ [OPTIONAL]
* zip _string_ [OPTIONAL]

**Example**

    {
      "trip": {
        "origin_attributes":{
          "lat":42.369075,
          "lng":-71.112259
        },
        "destination_attributes":{
          "lat":42.358058,
          "lng":-71.057109
        },
      "arrive_by": true,
      "trip_time": "2017-04-21T14:12:00.843-04:00"
      },
      "modes": ["paratransit", "transit", "walk"]
    }

#### Legacy Plan Request

**General Attributes**
* trip_purpose _string_ [OPTIONAL]
* itinerary_requests _array of trip requests_ [REQUIRED] (see below for details)

**Trip Request Attributes**
* start_location _Google Place_ [REQUIRED]
* end_location _Google Place_ [REQUIRED]
* trip_time _ISO8601 DateTime_ [OPTIONAL]
* departure_type _string_ [OPTIONAL] (valid values are ‘arrive’, ‘depart’)
* mode _array_ [OPTIONAL] an array of strings, defaults to all modes. Accepts "paratransit", "transit", "taxi", "uber", "walk", "bicycle", "car".

In addition, options may be passed outside of the trip object:

* user_profile _hash_ Updates the traveler's profile before planning the trip. Will accept the following options:

User Profile Hash:
* attributes _hash_ updates any of the passed attributes by key with the passed value. E.g. ({"first_name": "Madonna"}) The age integer attribute passes the user's age. If the age is blank, the user assumed to be eligible for age-dependent services

#### Results

A successful plan response will return the following attributes:

* id _integer_
* trip_id _integer_
* user_id _integer_
* arrive_by _boolean_
* trip_time _iso8601 datetime_
* accommodations _array of accommodation hashes_
* characteristics _array of eligibility hashes_
* purposes _array of purpose hashes_
* origin _place hash_
* destination _place hash_
* itineraries _array of itinerary hashes_

### 2. Select Itinerary

#### Description

Save itineraries to My Trips

#### URL

    POST /api/v1/itineraries/select

#### Request

**Include the following Parameters in the request**	

* select_itineraries _array_ Array of itineraries to be selected

**Example**

    {
      "select_itineraries": [
        {
          itinerary_id:"1"
        },
        {
          itinerary_id:"4"
        }
      ]
    }

#### Results

**Success**

200

**Failure**

Error Message


## 3. Book Itineraries

### Description

Book (and select) one or more itineraries

### URL

    POST /api/v1/itineraries/book

### Request

**Include the following Parameters in the request**	

* itinerary_id _int_
* guests _int_ (optional: RidePilot only) How many guests are traveling with you?
* attendants _int_ (optional: RidePilot only) How many attendants are traveling with you?
* purpose _int_ (optional: RidePilot only) What is the purpose code for this trip?
* return_time _iso8601 Time_ (optional) For 1-way trips, providing a return_time will automatically create a round trip and book both parts of the trip.

~~* assistant _boolean_ (optional: Ecolane only) Are you traveling with a certified assistant?~~
~~* children _int_ (optional: Ecolane only) How many children are traveling with you?~~
~~* companions _int_ (optional: Ecolane Only) How many companions are traveling with you?~~
~~* other_passengers _int_ (optional: Ecolane Only) How many other passengers are traveling with you?~~
~~* comments _string_ (optional: Ecolane Only) Leave comments for the driver.~~

**Example with RidePilot Parameters**

    {
      "booking_request": [
        {
          "itinerary_id": "44413",
          "guests": 1,
          "purpose": 1,
          "attendants": 0,
          "return_time": "2017-01-25T18:07:12+00:00"
        }
     ] 
    }

~~**Example with Ecolane Parameters**~~

    {
      "booking_request": [
        {
          "itinerary_id": "3",
          "assistant": true,
          "children": 1,
          "companions": 1,
          "note": "Honk twice.",
        },
        {
          "itinerary_id": "4",
          "assistant": true,
          "other_passengers": 3,
          "note": "I'm in door #3.",
        }   
      ]
    }

### Results

* booking_results _array_ array of itinerary booking results

(each element in the booking_results array contains the following:)

* trip_id _int_ 
* itinerary_id _int_
* booked _boolean_ True: Trip booked, False: Trip failed to book
* confirmation_id _text_ Give this number to the traveler, this is their trip confirmation number.
* wait_start _ISO8601 datetime_ Start of estimated pickup window.
* wait_end _ISO8601 datetime_ End of estimated pickup window.
* arrival _ISO8601 datetime_ Estimated arrival time.
* message _string_ Used when the trip fails to book
* negotiated_duration _float_ Estimated total trip duration in minutes.

**Example**

    {
      "booking_results": [
        {
          "trip_id": "2",
          "itinerary_id": "1",
          "booked": true,
          "confirmation": "12345",
          "wait_start": "ISO8601 Time",
          "wait_end": "ISO8601 TIME",
          "arrival": "ISO8601 Time",
          "message": "Optional Message"
        },
        {
          "trip_id": "2",
          "itinerary_id": "2",
          "booked": true,
          "confirmation": “12346”, 
          "wait_start": "ISO8601 Time",
          "wait_end": "ISO8601 TIME",
          "arrival": "ISO8601 Time",
          "message": "Optional Message"
        }
      ]
    }


### 4. Cancel/Unselect Itineraries

#### Description

Cancel 1 or more booked/selected itineraries

#### URL

    POST /api/v1/itineraries/cancel

#### Request

**Include the following Parameters in the url**	

* bookingcancellation_request _array_ of itinerary ids or booking_confirmations
* itinerary_id _int_ Points to the id of a trip booked through 1-Click

**Example**

    {
      "bookingcancellation_request": [
        {
          "itinerary_id": "3"
        },
        {
          "itinerary_id": "4"
        } 
      ]
    }

#### Results

* cancellation_results _array_ Array of results for each requested cancellation
* trip_id _int_
* itinerary_id _int_
* success _boolean_

### 5. Get Past Trips

#### Description

Get past trips for a traveler. Passing a max_results=N will limit the results to the N most recent trips planned. By default, N=10. Trips are return in descending order by date.

### URL

    GET api/v1/trips/past_trips

#### Request

Include authentication headers with request. Include the following query parameters in the request:
* max_results _int_ (optional) the maximum number of trips to return.  The default is 10

#### Results

A trips array will be returned. Each trip will contain a hash of 1 itinerary. (return trip itinerary deprecated)

{ "trips": [ { "0": { ITINERARY HASH } } ] }

Each itinerary hash will contain the following information

**ABOUT THE TRIP**
* trip_id _integer_
* origin _Google Place_
* destination _Google Place_

**ABOUT THE ASSOCIATED SERVICE**
* logo_url _string_
* phone _string_
* service_comments _hash_
* service_name _string_
* url _string_

**ABOUT THE ITINERARY ITSELF**
* arrival _iso8601 time_
* booking_confirmation (NOT YET SUPPORTED)
* comment _null_ (DEPRECATED)
* cost _float_ (same as fare)
* departure _iso8601 time_
* duration _float_ (total trip time in seconds)
* fare _float_ (same as cost)
* id _integer_
* json_legs _hash_ (hash of all leg details (walking directions, transit directions, shapes, etc.) from OpenTripPlanner)
* mode _string_
* product_id _integer_ (NOT YET SUPPORTED)
* status _string_ "active" (DEPRECATED)
* transfers _null_ (DEPRECATED)
* transit_time _float_ (total vehicle time in seconds)
* wait_time _null_ (NOT YET SUPPORTED)
* walk_distance _null_ (DEPRECATED)
* walk_time _float_ (total walk time in seconds)

### 6. Get Future Trip

#### Description

Get all the upcoming trips for a traveler. Passing a max_results=N will limit the results to the next N trips scheduled. By default, N=10. Trips are return in ascending order by date.

#### URL

    GET api/v1/trips/future_trips

#### Request

Include authentication headers with request. Include the following query parameters in the request:
* max_results _int_ (optional) the maximum number of trips to return.  The default is 10

#### Results

See past trips results, above.

### 7. Email Trip

#### Description

Email an itinerary.

#### URL

    POST api/v1/trips/email

#### Request

* email _string_ The email address where you want to send the trip.
* trip_id _int_ The ID of the trip. Note: The trip must have a selected itinerary.

Example Request

```
{
  "email_address": "admin@test.com",
  "trip_id": 222
}
```

#### Results

`200` on Success

## III Users

### 1. Sign Up

#### Description

Creates a new user in the system.

#### URL

POST /api/v1/sign_up 

#### Request

**Include the following Parameters**	

* email 
* password
* password_confirmation
* first_name (optional)
* last_name (optional)

**Example**

{ 
	"email": "test_user_01@camsys.com", 
	"password": "testpw", 
	"password_confirmation": "testpw", 
	"first_name": "Testy", 
	"last_name": "McTesterton" 
}

#### Results

**Success**

* message _string_
* email address _string_
* authentication_token _string_  

Email address and an authentication token.  The Authentication token must be passed in all future API requests.

 {
  "message": "User test_user_01@camsys.com successfully registered.",
  "email": "test_user_01@camsys.com",
  "authentication_token": "CCKPq3N9u9Sks2mDpQwi"
}

**Failure**

An error message.

{
  "message": "User test_user_02@camsys.com could not be created.",
  "errors": {
    "email": [
      "has already been taken"
    ],
    "password_confirmation": [
      "doesn't match Password"
    ]
  }
}

### 2. Sign In

#### Description

Establishes user identity for further interaction with the system.  

#### URL
    
    POST /api/v1/sign_in 

#### Request

**Include the following Parameters**	

* email 
* password

**Example**

    {
      "session": 
        {
          "email": "dedwards@camsys.com",
          "password": "welcome1"
        }
    }

#### Results

**Success**

* email address _string_
* authentication_token _string_
* first_name _string_
* last_name _string_
* last_origin _Google Place_ The origin of the last trip planned by this traveler.  
* last_destination _Google Place_ The destination of the last trip planned for this traveler.  

Email address and an authentication token.  The Authentication token must be passed in all future API requests.

    {"email":"dedwards@camsys.com","authentication_token":"vEUuxxx5zH9Z1wgZQ7PU"}

**Failure**

An error message.

### 3. Sign Out

#### Description 

Logout a user.  (Invalidate the authentication token.)

#### URL

    POST api/v1/sign_out

#### Request

**Include the following Parameters**	

* user_token

**Example**

    {"user_token":"dt8bjR77UV3sP1u7S6U-"}

#### Results

**Success**

A success message

**Failure**

An error message

### 4. Get Traveler Profile

#### Description

Get Traveler profile of the currently logged in user. 

#### URL

    GET api/v1/users/profile

#### Request

**Example**

    GET http://oneclick-pa-qa.herokuapp.com/api/v1/users/profile

#### Results

* email _string_
* first_name _string_
* last_name _string_
* lang _string_ preferred language of the traveler
* characteristics _array_ Hash array of answered characteristics questions
* accommodations _array_ Hash array of accommodations questions that were answered as "Yes"
* preferred_modes _array_ Array of modes that the traveler prefers to use.  This can be used to hide certain modes by default.

**Example**

    {
      "email":"GeorgePBurdell@example.com",
      "first_name":"George", 
      "last_name":"Burdell", 
      "lang": "en",
      "characteristics": [
        {
          "name": "Disabled",
          "code": "disabled",
          "note": "Do you have a permanent or temporary disability?",
          "value": true
        },
        {
          "name": "Veteran",
          "code": "veteran",
          "note": "Are you a military veteran?",
          "value": false
        }
      ],
      "accommodations": [
        {
          "name": "Folding wheelchair accessible.",
          "code": "folding_wheelchair_accessible",
          "note": "Do you need a vehicle that has space for a folding wheelchair?"
        },
        {
          "name": "Motorized wheelchair accessible.",
          "code": "motorized_wheelchair_accessible",
          "note": "Do you need a vehicle than has space for a motorized wheelchair?"
        },
        {
          "name": "Curb-to-curb",
          "code": "curb_to_curb",
          "note": "Do you need delivery to the curb in front of your home?"
        }
      ],
      "preferred_modes": [
        "mode_paratransit",
        "mode_transit"
      ]
    }

### 5. Update Traveler Profile

#### Description

Update Traveler profile of the currently logged in user. It's currently customized for FindMyRidePA.  Should be generalized.

#### URL

    POST api/v1/users/update

#### Request

**Include the following Parameters in the request**	

* attributes _json_ Contain a JSON hash of supported attributes (see below) to be updated.
* characteristics _json_ Contains hash of characteristic codes and values (true/false)
* accommodations _json_ Contains hash of accommodations codes and values (true/false)

Supported Attributes
* first_name _string_
* last_name _string_
* email _string_ 
* lang _string_ (e.g., 'en', 'es')
* preferred_trip_types _array_ Array of trip types (e.g., 'mode_taxi', 'mode_transit', etc.)
* preferred_modes _array_ (DEPRECATED) Alias for preferred_trip_types

**Example**

    {
      "attributes": {
        "email": "gpburdell@gmail.com", 
        "first_name": "average", 
        "last_name": "Big D",
        "lang": "en",
        "preferred_trip_types": ["mode_transit", "mode_paratransit"]
      },
      "characteristics": {
        "over_65": false,
        "disability": true
      },
      "accommodations": {
        "wheelchair": false
      }
    }


#### Results

* will return status code 200 if user info was updated successfully


### 6. Update Traveler Password

#### Description

Update the password of the currently logged in user.

#### URL

    POST api/v1/users/password

#### Request

**Include the following Parameters in the request**	

* password _string_ 
* password_confirmation _string_ 

**Example**

    {"password":"welcome2","password_confirmation":"welcome2"}

#### Results

* will return status code 200 if user info was updated successfully or a 400/406 if the update did not succeed.


### 7. Send Reset Password Email

#### Description

Send an email to the user with password reset instructions

#### URL

    localhost:3000/api/v1/users/request_reset

#### Request

**Include the following Parameters in the request**	

* email _string_ 


**Example**

    {
        "email":"jsmith@example.com"
    }
    

#### Results

* will return status code 200 and send an email to the user.


### 8. Reset a Password from Reset Token

#### Description

Reset a user's password from a password reset token. 

#### URL

    POST /api/v1/users/reset

#### Request

**Include the following Parameters in the request**	

* password _string_ 
* password_confirmation _string_ 
* reset_password_token _string_ This token is provided in URL, in the email sent by 33. Send Reset Password Email

**Example**
    
    {
      "password": "welcome2", 
      "password_confirmation":"welcome2", 
      "reset_password_token":"djejesjaklsdvlk2929"
    }

#### Results

The call will return with a status code and a message

* will return status code 200 if the password is reset
* will return status code 400 if the password or password_confirmation is missing
* will return status code 403 if reset_password_token is invalid
* will return status code 406 if the password is unacceptable




## IV Translations