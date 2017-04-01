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

## II Trips

### 1. Select Itinerary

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

## 2. Cancel/Unselect Itineraries

### Description

Cancel 1 or more booked/selected itineraries

### URL

    POST /api/v1/itineraries/cancel

### Request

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

### Results

* cancellation_results _array_ Array of results for each requested cancellation
* trip_id _int_
* itinerary_id _int_
* success _boolean_

## III Users

### 1. Sign In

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

### 2. Sign Out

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

True

**Failure**

False

### 3. Get Traveler Profile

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
* accommodations _array_ Hash array of answered accommodations questions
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
          "note": "Do you have a permanent or temporary disability?"
        },
        {
          "name": "Veteran",
          "code": "veteran",
          "note": "Are you a military veteran?"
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

### 4. Update Traveler Profile

#### Description

Update Traveler profile of the currently logged in user. It's currently customized for FindMyRidePA.  Should be generalized.

#### URL

    POST api/v1/users/update

#### Request

**Include the following Parameters in the request**	

* attributes _json_ Contain attributes to be updated.
* characteristics _json_ Contains updated characteristics questions.
* accommodations _json_ Contains updated accommodations question.
* password _string_ Updated Password
* password_confirmation _string_ Confirm your password
* lang _string_ Preferred language
* preferred_modes _array_ Array of preferred modes

Supported Attributes
* first_name _string_
* last_name _string_
* email _string_ 
* lang _string_ (e.g., 'en', 'es')
* walking_speed _string_ [slow = 2mph, average = 3mph, fast = 4mph]
* walking_distance _float_ Maximum miles a person is willing to walk.

**Example**

    {
      "attributes": 
      {
        email: "dedwards@camsys.com", 
        walking_speed: "average", 
        walking_distance: "2.5"
      },
      "characteristics":
      {
        veteran: true,
        ada_eligible: false
      },
      "accommodations":
      {
        stretcher: false,
        folding_wheelchair: true
      },
      "booking":
      [ 
        { "service_id": 3, "user_name": "bob@bob.bob", "password": "B0B" }
      ],
      "lang":"es",
      "preferred_modes", ["mode_paratransit", "mode_transit"]
    }


#### Results

* will return status code 200 if user info was updated successfully, 400 if not
* message _string_
* booking["result"] _boolean_ If booking profile info was passed, did it all authenticate successfully?
* booking["message"] _string_ Message describing the outcome of booking info authentication.

## IV Translations





