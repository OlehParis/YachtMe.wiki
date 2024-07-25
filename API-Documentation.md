# YachtMe API Documentation

## Overview

The YachtMe API provides endpoints for managing yachts and bookings on the YachtMe platform. This documentation outlines the available endpoints, their purposes, and how to use them.

Base Url 
```bash
https://....
```

## Authentication 

### Get the Current User

Returns the information about the current user that is logged in.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/session
  - Body: none

- Successful Response when there is a logged in user

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "Nick",
        "lastName": "Doe",
        "email": "NickDoe.first@gmail.com",
        "username": "broker"
      }
    }
    ```
