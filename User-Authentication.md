
# Sign Up

## Description

Create a new user.

## URL
    
    POST /api/v2/sign_up 

## Request

**Include the following Parameters, wrapped in a user object**	

* email 
* password

**Example**

    {
      "user": {
        "email": "testuser@camsys.com",
        "password": "testpassword"
      }
    }
