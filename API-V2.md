# API Documentation Table of Contents
1. [[General API Notes|API-V2#general-api-notes]]
1. [[Authentication|API-V2#authentication]]
1. [[Agencies|API-V2#agencies]]
1. [[Feedback|API-V2#feedback]]
1. [[Places|API-v2#places]]
1. [[Stomping Grounds|API-V2#stomping-grounds]]
1. [[Travel Patterns|API-V2#travel-patterns]]
1. [[Trips|API-V2#trips]]
1. [[Users|API-V2#users]]
1. [[Alerts|API-V2#alerts]]
1. [[Services|API-V2#services]]

# General API Notes

## Format of URL

    <base_url>/api/v2/<object>/<method>

## Authentication

In order to make trip requests, save personal POIs and other actions that require a user to be logged in a X-User-Email and X-User-Token must be passed along with the request as a header. 

Example: 

    --header "X-User-Email: dedwards@camsys.com" --header "X-User-Token: vEUuxxx5zH9Z1wgZQ7PU"

If these headers are not provided, then it is assumed that a guest users is making the request.

### Guest User Authentication

Some calls may be associated with guest users, which do not generally require authentication tokens. To associate a call with a guest user, pass the X-User-Email header with the guest user's email address (should be of the form "guest_XXXXXXXXXXXX@example.com"), but not the X-User-Token header.



# User Authentication


## 1. Sign Up

### Description
Create a new user and sign them in.

### Url
    POST api/v2/sign_up
    POST api/v2/users

### Request
Request may contain the following parameters, wrapped in a user object:

* email _str_ User email. Must be a valid email address, and must be unique. [REQUIRED]
* password _str_ Must be at least 6 characters. [REQUIRED]
* password_confirmation _str_ Must match password. [REQUIRED]
* first_name _str_ [OPTIONAL]
* last_name _str_ [OPTIONAL]

Example:

```
{
	"user": { 
		"email": "test_user_09@camsys.com", 
		"password": "testpw",
		"password_confirmation": "testpw",
		"first_name": "Testy", 
		"last_name": "McTesterton"
	} 
}
```

### Response
If successful, will return a success message and a session hash with authentication token. For example:

```
{
    "status": "success",
    "data": {
        "message": "User Signed Up Successfully",
        "session": {
            "email": "test_user_10@camsys.com",
            "authentication_token": "AuEBdhuvC4VxPDFDnSp2"
        }
    }
}
```


## 2. Sign In

### Description
Sign in an existing user, receiving auth token in response. After 3 failed attempts, account will be locked for 10 minutes.

### Url
    POST api/v2/sign_in

### Request
Request must contain the following parameters, wrapped in a user object:

* email _str_ [REQUIRED]
* password _str_ [REQUIRED]

Example:

```
{
	"user": { 
		"email": "test_user_09@camsys.com", 
		"password": "testpw"
	} 
}
```

### Response
If successful, will return a success message and a session hash with authentication token. For example:

```
{
    "status": "success",
    "data": {
        "message": "User Signed Up Successfully",
        "session": {
            "email": "test_user_10@camsys.com",
            "authentication_token": "AuEBdhuvC4VxPDFDnSp2"
        }
    }
}
```


## 3. Sign Out

### Description
Sign out a user, reseting their auth token.

### Url
    DELETE api/v2/sign_out

### Request
Request must include X-User-Email and X-User-Token headers to identify user. No request body is needed.

### Response
If successful, will return a success message. For example:

```
{
    "status": "success",
    "data": {
        "message": "User test_user_09@camsys.com successfully signed out."
    }
}
```


## 4. Reset Password

### Description
Reset user's password with a randomly generated one, based on user email address. Sends the user an email with the new password.

### Url
    
ACTION api/v2/users/reset_password

### Request
Include a email field inside a user object. For example:

```
{
    "user": {
        "email": "user@email.com"
    }
}
```

### Response

If successful, a 200 response will be returned with a message confirming that a password reset email was sent.
A 400 response and an error message will be returned if the email does not exist.

## 4. Resend Email Confirmation

### Description
Resend the devise email confirmation, based on user email address. Sends the user an email with the confirmation link.

### Url
    
ACTION api/v2/users/resend_email_confirmation

### Request
Include a email field inside a user object. For example:

```
{
    "user": {
        "email": "user@email.com"
    }
}
```

### Response

If successful, a 200 response will be returned with a message confirming that a new email confirmation message has been sent.
A 400 response and an error message will be returned if the email does not exist.

# Agencies

## 1. Get Agencies

### Descriptions

Returns a list of all agencies, optionally filtered by agency type ("transportation" or "partner").

### URL

    GET api/v2/agencies

### Request

URL may include the following query strings:

* type _str_ Either "transportation" or "partner" [OPTIONAL]

### Response

Successful response will receive a 200 code and a list of agencies JSON, for example:
```
{
    "status": "success",
    "data": {
        "agencies": [
            {
                "id": 1,
                "name": "Test Transpo Agency",
                "type": "TransportationAgency",
                "logo": "http://localhost:3000/uploads/transportation_agency/logo/1/thumb_parrot.gif",
                "phone": "555-555-5555",
                "email": "email@email.email",
                "url": "http://www.testsite.org",
                "description": null
            }
            {
                "id": 9,
                "name": "Test Partner Agency",
                "type": "PartnerAgency",
                "logo": "http://localhost:3000/uploads/partner_agency/logo/9/thumb_parrot.gif",
                "phone": "(555)555-5555",
                "email": "test_partner_agency@oneclick.com",
                "url": "http://www.test-partner-agency-url.gov",
                "description": null
            }
        ]
    }
}
```

# Feedback

## 1. Create Feedback

### Description

Leave rating and/or comments for a particular transportation service, or the program in general.

### URL

    POST api/v2/feedbacks

### Request

May include X-User-Email and X-User-Token headers to associate feedback with the logged-in user.

Request body may include the following parameters, wrapped in a "feedback" object:

* feedbackable_id _int_ ID of the service to lead feedback for, or null if leaving general feedback
* feedbackable_type _str_ Should say "Service", or null if leaving general feedback
* rating _int_ between 0 and 5, or null if no rating is given
* review _text_
* email _str_
* phone _str_

### Response

Will receive a 200 response on successful creation of feedback, or a failure/error response code otherwise.


## 2. Get Feedbacks List

### Description
Returns a list of the authenticated user's feedbacks, along with info about their acknowledgement status.

### Url
    
    GET api/v2/feedbacks

### Request
Must include X-User-Email and X-User-Token headers to get a user's feedback.

### Response

Sample response:
```
{
    "status": "success",
    "data": {
        "feedbacks": [
            {
                "id": 6,
                "rating": 5,
                "review": "OCC is GREAT!!!",
                "created_at": "2017-10-11T10:42:56.598-04:00",
                "acknowledged": true,
                "email": null,
                "phone": null,
                "subject": "General",
                "acknowledgement_comment": "Thanks for the feedback!",
                "acknowledged_at": "2017-12-07T14:48:33.103-05:00",
                "acknowledged_by": "Glorpy McFneepazoid"
            }
        ]
    }
}
```

# Places

## 1. Search for Places

### Description

Pass in a search string and find all landmarks and stomping grounds that match the string.

### URL

    GET api/v2/places?name=<string>

_note:_ The search string looks for matches, including all name strings that contain the passed search term, case-insensitive.

### Request

**OPTIONALLY** includes X-User-Email and X-User-Token headers. If these headers are present, the search will search over the user's stomping grounds, otherwise the search will only search over landmarks.

### Response

Includes an array of landmarks and stomping grounds.  Results are returned using the Google Place format.

Example Response:

```
{
    "status": "success",
    "data": {
        "places": [
            {
                "address_components": [
                    {
                        "long_name": "101",
                        "short_name": "101",
                        "types": [
                            "street_number"
                        ]
                    },
                    {
                        "long_name": "Station Landing",
                        "short_name": "Station Landing",
                        "types": [
                            "route"
                        ]
                    },
                    {
                        "long_name": "Medford",
                        "short_name": "Medford",
                        "types": [
                            "locality",
                            "political"
                        ]
                    },
                    {
                        "long_name": "02155",
                        "short_name": "02155",
                        "types": [
                            "postal_code"
                        ]
                    },
                    {
                        "long_name": "MA",
                        "short_name": "MA",
                        "types": [
                            "administrative_area_level_1",
                            "political"
                        ]
                    }
                ],
                "formatted_address": "101 Station Landing",
                "geometry": {
                    "location": {
                        "lat": "42.401697",
                        "lng": "-71.081818"
                    }
                },
                "id": 1,
                "name": "Work"
            },
            {
                "address_components": [
                    {
                        "long_name": "101",
                        "short_name": "101",
                        "types": [
                            "street_number"
                        ]
                    },
                    {
                        "long_name": "Station Landing",
                        "short_name": "Station Landing",
                        "types": [
                            "route"
                        ]
                    },
                    {
                        "long_name": "Medford",
                        "short_name": "Medford",
                        "types": [
                            "locality",
                            "political"
                        ]
                    },
                    {
                        "long_name": "02155",
                        "short_name": "02155",
                        "types": [
                            "postal_code"
                        ]
                    },
                    {
                        "long_name": "MA",
                        "short_name": "MA",
                        "types": [
                            "administrative_area_level_1",
                            "political"
                        ]
                    }
                ],
                "formatted_address": "101 Station Landing",
                "geometry": {
                    "location": {
                        "lat": "42.401697",
                        "lng": "-71.081818"
                    }
                },
                "id": 2,
                "name": "Work"
            }
        ]
    }
}
```



# Stomping Grounds


## 1. Get Index of Stomping Grounds

### Description

Get a list of a user's stomping grounds.  This is also known as a personal address list (PAL).

### URL

    GET api/v2/stomping_grounds

### Request

**MUST** include X-User-Email and X-User-Token headers.

### Response

Includes an array of stomping grounds.  Like all places, stomping grounds are returned using the Google Place format.

Example Response:

```
{
    "status": "success",
    "data": {
        "stomping_grounds": [
            {
                "id": 2,
                "name": "Work",
                "address_components": [
                    {
                        "long_name": "101",
                        "short_name": "101",
                        "types": [
                            "street_number"
                        ]
                    },
                    {
                        "long_name": "Station Landing",
                        "short_name": "Station Landing",
                        "types": [
                            "route"
                        ]
                    },
                    {
                        "long_name": "Medford",
                        "short_name": "Medford",
                        "types": [
                            "locality",
                            "political"
                        ]
                    },
                    {
                        "long_name": "02155",
                        "short_name": "02155",
                        "types": [
                            "postal_code"
                        ]
                    },
                    {
                        "long_name": "MA",
                        "short_name": "MA",
                        "types": [
                            "administrative_area_level_1",
                            "political"
                        ]
                    }
                ],
                "formatted_address": "101 Station Landing, Medford, MA 02155",
                "geometry": {
                    "location": {
                        "lat": 42.401697,
                        "lng": -71.081818
                    }
                }
            }
        ]
    }
}
```


## 2. Delete a Stomping Ground

### Description

Delete a user's stomping ground from his/her personal address list.

### URL

    DELETE api/v2/stomping_grounds/<id>

### Request

**MUST** include X-User-Email and X-User-Token headers.

### Response

**200** Successfully deleted the stomping ground.

**404** No stomping ground found with that ID.

## 3. Create a Stomping Ground

### Description

Create a stomping ground for a user.

### URL

    POST api/v2/stomping_grounds

### Request

**MUST** include X-User-Email and X-User-Token headers.

The stomping ground info should be passed in the Google Place format.

**MUST** include Lat/Lng

Example request params for creating a new stomping ground:

```
{
  "stomping_ground": {
    "name": "Doctor",
    "address_components": [
      {
        "long_name": "17",
        "short_name": "17",
        "types": [
          "street_number"
        ]
      },
      {
        "long_name": "Park Avenue",
        "short_name": "Park Avenue",
        "types": [
          "route"
        ]
      },
      {
        "long_name": "Somerville",
        "short_name": "Somerville",
        "types": [
          "locality",
          "political"
        ]
      },
      {
        "long_name": "02144",
        "short_name": "02144",
        "types": [
          "postal_code"
        ]
      },
      {
        "long_name": "MA",
        "short_name": "MA",
        "types": [
          "administrative_area_level_1",
          "political"
        ]
      }
    ],
    "formatted_address": "17 Park Avenue, Somerville, MA 02144",
    "geometry": {
      "location": {
        "lat": 42.39827,
        "lng": -71.122898
      }
    }
  }
}
```

### Response

**200** Successfully created the stomping ground.

## 4. Update a Stomping Ground

### Description

Update an existing stomping ground for a user.

### URL

    PUT api/v2/stomping_grounds/<id>

### Request

**MUST** include X-User-Email and X-User-Token headers.

The stomping ground info should be passed in the Google Place format.

**MUST** include Lat/Lng

Example request params for creating a new stomping ground:

```
{
  "stomping_ground": {
    "name": "Doctor",
    "address_components": [
      {
        "long_name": "17",
        "short_name": "17",
        "types": [
          "street_number"
        ]
      },
      {
        "long_name": "Park Avenue",
        "short_name": "Park Avenue",
        "types": [
          "route"
        ]
      },
      {
        "long_name": "Somerville",
        "short_name": "Somerville",
        "types": [
          "locality",
          "political"
        ]
      },
      {
        "long_name": "02144",
        "short_name": "02144",
        "types": [
          "postal_code"
        ]
      },
      {
        "long_name": "MA",
        "short_name": "MA",
        "types": [
          "administrative_area_level_1",
          "political"
        ]
      }
    ],
    "formatted_address": "17 Park Avenue, Somerville, MA 02144",
    "geometry": {
      "location": {
        "lat": 42.39827,
        "lng": -71.122898
      }
    }
  }
}
```

### Response

**200** Successfully created the stomping ground.

**404** Unable to find a stomping ground with that ID.



# Travel Patterns

## 1. Get Travel Patterns

### Description

Sends back a list of Travel Patterns 

### Url
    
GET api/v2/travel_patterns

### Request

Send the params as part of the URL query string. All params are optional. 
The API will only return Travel Patterns that:
* Belong to the same Agency as the Traveler
* Matches all of the provided params

### EXAMPLE

```
{
    "origin": {"lat": 42.0, "lon": 42.0},
    "destination": {"lat": 42.0, "lon": 42.0},
    "purpose": "Medical Emergency",
    "date": "2022-08-25",
    "start_time": 43200
}
```

### Response

**200** Includes JSON of matching travel patterns and aggregated service schedules

**404** No Matching Travel Patterns Found

# Trips

## 1. Plan Trip

### Description
Plans a trip based on parameters and options, building itineraries for each trip type and available service, returning a JSON hash of the trip and its itineraries.

### Url

    POST api/v2/trips
    POST api/v2/trips/plan

### Request

May include X-User-Email and X-User-Token headers to associate feedback with the logged-in user.

Request body should include the following parameters, wrapped in a "trip" object:

* origin_attributes _place hash_ At minimum, should include lat and lng floats or a google place hash
* destination_attributes _place hash_ At minimum, should include lat and lng floats or a google place hash
* trip_time  _iso8601 time_
* arrive_by _bool_
* purpose _str_

In addition, options may be passed outside of the trip object:

* trip_types _array of strs_ Options include "transit", "paratransit", "taxi", "walk", "car", "bicycle", "uber". Defaults to all.
* only_filters _array of strs_ If only_filters are provided, services will ONLY be filtered by the ones passed. By default, ALL filters are included. Options include "schedule", "geography", "accommodation", "eligibility", and "purpose". 
* except_filters _array of strs_ Like only_filters, but SKIPS any specified filters. By default, NO filters are skipped.
* user_profile _hash_ Updates the traveler's profile before planning the trip. Will accept the following options:

User Profile Hash:
* age int pass the user's age. If the age is blank, the user assumed to be eligible for age-dependent services
* attributes _hash_ updates any of the passed attributes by key with the passed value. E.g. ({"first_name": "Madonna"})
* eligibilities _hash_ pass a set of key-value pairs where the key is the eligibility code and the value is true/false, and it will update those eligibilities for that user
* accommodations _hash_ same as for eligibilities
* trip_types _hash_ similar to eligibilities and accommodations, but pass a hash where the keys are trip types for the user's preferred trip types array
* booking_profile _hash_ update the user's booking profiles with an array of hashes of booking profile attributes

Place Hashes may include the following keys:
* lat _float_
* lng _float_
* name _str_
* street_number _str_
* route _str_
* city _str_
* state _str_
* zip _str_
* google_place_attributes _google place hash_

EXAMPLE:
```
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
		"trip_time": "2017-08-21T14:12:00.843-04:00",
		"purpose": "metallica_concert"
	},
	"trip_types": ["paratransit", "taxi", "transit"],
        "except_filters": ["schedule"]
}
```

### Response

Response conforms to JSend specification. Data object will contain a "trips" object, with nested itineraries array.



## 2. Plan Multiday Trip

### Description
Similar to plan, but an array of trip_times is passed, and an array of trips is returned.

### Url
    ACTION api/v2/example_url

### Request
Same format as request for basic Plan call, except that trip_time is not passed within the trip object. Instead, outside of the trip object:

* trip_times _array of iso8601 times_


### Response

Data object in response will contain a "trips" array, with one trip for each passed trip_time. Each element in the trips array will be a trip object of the same format of that returned in the basic Plan call.


## 3. Show Trip

### Description
Sends back details about an already planned trip based on the trip's ID. Requires user auth headers for non-guest trips.

### Url
    
GET api/v2/trips/:id

### Request

Send the trip's database ID as part of the URL string.

### Response

Sends back JSON of the trip, in the same format as returned by the plan call.



# Users


## 1. View Profile

### Description

API call for a traveler to view his or her profile.

### Url
    GET api/v2/users

### Request

MUST include X-User-Email and X-User-Token header.

### Response

Successful response will receive a 200 code and a user profile object that contains the following:

* first_name _str_
* last_name _str_
* age _integer_
* email _str_
* accommodations _array_ Array of required accommodations.  Each element in the array will contain the name, note, question, and code for the accommodation.
* eligibilities _array_ Array of answered eligibility questions.  Each element in the array will contain the name, note, question, code and answer to the eligibility question.
* preferred_locale _str_ Two-letter abbreviation for a user's preferred language.
* trip_types _str_ List of trip type hashes that the user prefers e.g., [{code: 'transit', name: 'Transit', value: true}, {code: 'bicycle', name: 'Bicycle', value: false}, . . .

Example Response:
```
{
    "status": "success",
    "data": {
        "user": {
            "first_name": "George",
            "last_name": "Burdell",
            "email": "GPBurdell@oneclick.com",
            "age": 22,
            "eligibilities": [
              {
                "name": "Disabled",
                "code": "disabled",
                "note": "I have a disability?",
                "question: "Do you have a disability?",
                "value": true
              },
              {
                "name": "Veteran",
                "code": "veteran",
                "note": "I am a veteran.",
                "question": "Are you a military veteran?",
                "value": false
              }
            ],
            "accommodations": [
              {
                "name": "Folding wheelchair accessible.",
                "code": "folding_wheelchair_accessible",
                "note": "I need a vehicle that has space for a folding wheelchair."
                "question": "Do you need a vehicle that has space for a folding wheelchair?"
              }
            ],
            "preferred_locale": "en",
            "trip_types": [
              { 
                code: "transit",
                name: "Transit",
                value: true
              },
              { 
                code: "bicycle",
                name: "Bicycle",
                value: false
              }
            ]
        }
    }
}
```

## 2. Update Profile

### Description

API call for a traveler to update his or her profile.

### Url
    PUT api/v2/users

### Request

MUST include X-User-Email and X-User-Token header.

The request should include a JSON hash with the following parameters.

* attributes _hash_ with the following _string_ attributes email, first_name, last_name, preferred_locale, password, and password_confirmation
* eligibilities _hash_ with the following format `{eligibility_code: true/false, another_eligibility_code: true/false}`
* accommodations _hash_ with the following format `{accommodation_code: true/false, another_accommodation_code: true/false}`
* trip_types _hash_ with the following format {mode_code: true/false, another_mode_code: true/false}`

Example Request:

```
{
  "attributes": {
    "email": "gpburdell@gmail.com", 
    "first_name": "George", 
    "last_name": "Burdell",
    "age", 22,
    "preferred_locale": "es",
    "password": "welcome1",
    "password_confirmation": "welcome1"
  },
  "eligibilities": {
  	"veteran": true,
  	"disabled": false
  },
  "accommodations": {
  	"folding_wheelchair_accessible": true
  },
  "trip_types":  {
        "transit": true,
        "bicycle": true
  }
}
```

### Response

Successful response will receive a 200 code and a user profile object that contains the full user profile.


## 3. Subscribe/Unsubscribe

### Description

Subscribes or unsubscribes authenticated user from email update lists.

### Url

```
POST api/v2/users/subscribe
POST api/v2/users/unsubscribe
```

### Request

Must include X-User-Email header, but X-User-Token is not required.

### Response

On success, sends a 200 code and a confirmation message.



# Alerts

## 1. Get Alerts

### Description

Get alerts for a logged in user.  If a user is not logged in, get general alerts.

### Url
 ```   
GET api/v2/alerts
```
### Request

For logged in users, the `X-User-Email`, and `X-User-Token` headers should be passed.

### Response

```
{
    "status": "success",
    "data": {
        "user_alerts": [
            {
                "id": 15,
                "subject": "Open Early Friday",
                "message": "This Friday, we will be open at 6AM instead of 8AM."
            },
            {
                "id": 12,
                "subject": "Closed Monday",
                "message": "This monday we will be closed."
            }
        ]
    }
}
```
## 2. Acknowledge Alert

### Description

A user can acknowledge an alert, and it will stop being returned by the Get Alerts call.

### Url
```    
PUT api/v2/alerts/<id>
```
### Request

The `X-User-Email`, and `X-User-Token` headers are required to acknowledge an alert.

The request should be formatted as follows.

```
{
  "user_alert": {
    "acknowledged": true
  }
}
```

### Response

```
{
    "status": "success",
    "data": {
        "message": "Updated"
    }
}
```


# Services

## 1. Index

### Description
Returns all services, optionally filtered by service type.

### Url
GET api/v2/services

### Request
Optional `type` URL param may be passed, with one of the following values: `transit`,`paratransit`,`taxi`, or `uber`.

e.g.
```
api/v2/services?type=transit
```

### Response
```
{
    "status": "success",
    "data": {
        "services": [
            {
                "id": 1,
                "name": "Test Paratransit Service 1",
                "type": "Paratransit",
                "logo": "http://localhost:3000/uploads/paratransit/logo/1/thumb_leaf.jpeg",
                "url": "http://url",
                "email": "email@email.com",
                "phone": "+18920399823",
                "formatted_phone": "(892) 039-9823",
                "description": "English Comment",
                "rating": 2.3333333333333335,
                "ratings_count": 3,
                "schedules": [
                    {
                        "day": 1,
                        "start_time": 21600,
                        "end_time": 72000
                    },
                    {
                        "day": 2,
                        "start_time": 21600,
                        "end_time": 72000
                    }
                ],
                "accommodations": [
                    {
                        "code": "wheelchair",
                        "name": "Wheelchair",
                        "note": "missing key accommodation_wheelchair_note",
                        "question": "missing key accommodation_wheelchair_question"
                    },
                    {
                        "code": "folding_wheelchair",
                        "name": "Folding Wheelchair",
                        "note": "missing key accommodation_folding_wheelchair_note",
                        "question": "missing key accommodation_folding_wheelchair_question"
                    }
                ],
                "eligibilities": [],
                "purposes": [
                    {
                        "code": "grocery",
                        "name": "Grocery",
                        "note": "missing key purpose_grocery_note",
                        "question": "missing key purpose_grocery_question"
                    }
                ]
            }
        ]
    }
}
```


============================

# Example Section

## 1. Example API Call

### Description

### Url
    
ACTION api/v2/example_url

### Request

### Response





