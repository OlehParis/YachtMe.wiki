# YachtMe API Documentation

## Overview

The YachtMe API provides endpoints for managing yachts and bookings on the YachtMe platform. This documentation outlines the available endpoints, their purposes, and how to use them.

Base Url 
```bash
https://....
```

## USER AUTHENTICATION/AUTHORIZATION

### All endpoints that require authentication

All endpoints that require a current user to be logged in.

- Request: endpoints that require authentication
- Error Response: Require authentication

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Authentication required"
    }
    ```

### All endpoints that require proper authorization

All endpoints that require authentication and the current user does not have the
correct role(s) or permission(s).

- Request: endpoints that require proper authorization
- Error Response: Require proper authorization

  - Status Code: 403
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Forbidden"
    }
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

- Successful Response when there is no logged in user

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "user": null
    }
    ```


### Log In a User

Logs in a current user with valid credentials and returns the current user's
information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/session
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- Successful Response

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
        "email": "nickDoe.fist@gmail.com",
        "username": "broker"
      }
    }
    ```

- Error Response: Invalid credentials

  - Status Code: 401
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Invalid credentials"
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request", 
      "errors": {
        "credential": "Email or username is required",
        "password": "Password is required"
      }
    }
    ```
## Sign Up a User

Creates a new user, logs them in as the current user, and returns the current
user's information.

- Require Authentication: false
- Request

  - Method: POST
  - URL: /api/users
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "secret password"
    }
    ```

- Successful Response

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

- Error response: User already exists with the specified email

  - Status Code: 500
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists"
      }
    }
    ```

- Error response: User already exists with the specified username

  - Status Code: 500
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "User already exists",
      "errors": {
        "username": "User with that username already exists"
      }
    }
    ```

- Error response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request",
      "errors": {
        "email": "Invalid email",
        "username": "Username is required",
        "firstName": "First Name is required",
        "lastName": "Last Name is required"
      }
    }
    ```

### Yacht Management

## Get all Yacht (based on client location filtered by the city)

Returns all the yachts.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/yachts
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Yachts": [
        {
          "id": 1,
          "ownerId": 1,
          "address": "1244 Collins ave",
          "city": "Miami",
          "state": "California",
          "country": "United States of America",
          "lat": 37.7645358,
          "lng": -122.4730327,
          "name": "WaveCutter",
          "description": "Nice Yacht",
          "price": 2400,
          "length": 43,
          "year": 2019
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "previewImage": "image url"
        }
      ]
    }
    ```

### Get all Yachts owned by the Current User

Returns all the yachts owned (created) by the current user.

- Require Authentication: true
- Request

  - Method: GET
  - URL: /api/yachts/current
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "Yachts": [
        {
          "id": 1,
          "ownerId": 1,
          "address": "Collins ave",
          "city": "Miami",
          "state": "Florida",
          "country": "United States of America",
          "lat": 37.7645358,
          "lng": -122.4730327,
          "name": "Wave Cutter",
          "description": "Greate Boat",
          "price": 3000,
          "length": 43,
          "year": 2019
          "createdAt": "2021-11-19 20:39:36",
          "updatedAt": "2021-11-19 20:39:36",
          "previewImage": "image url"
        }
      ]
    }
    ```

### Get details of a Yacht from an id

Returns the details of a yacht specified by its id.

- Require Authentication: false
- Request

  - Method: GET
  - URL: /api/yachts/:yachtId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "ownerId": 1,
      "address": "123 Disney Lane",
      "city": "San Francisco",
      "state": "California",
      "country": "United States of America",
      "lat": 37.7645358,
      "lng": -122.4730327,
      "name": "App Academy",
      "description": "Place where web developers are created",
      "price": 123,
      "length": 43,
      "year": 2019
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36",
      
      "YachtImages": [
        {
          "id": 1,
          "url": "image url",
          "preview": true
        },
        {
          "id": 2,
          "url": "image url",
          "preview": false
        }
      ],
      "Owner": {
        "id": 1,
        "firstName": "Nick",
        "lastName": "Doe"
      }
    }
    ```

- Error response: Couldn't find a Yacht with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Yacht couldn't be found"
    }
    ```

## Post a Yacht

Creates and returns a new yacht.

- Require Authentication: true
- Request

  - Method: POST
  - URL: /api/yachts
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "address": "1322 Collins ave",
      "city": "Miami",
      "state": "Florida",
      "country": "United States of America",
      "lat": 37.7645358,
      "lng": -122.4730327,
      "name": "Waves",
      "description": "Amazing boat",
      "price": 1233,
      "length": 43,
      "year": 2019
      
    }
    ```

- Successful Response

  - Status Code: 201
  - Headers:
    - Content-Type: application/json
  - Body:

      ```json
    {
      "message": "Succsess"
    }
    ```

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "ownerId": 1,
      "address": "123 Disney Lane",
      "city": "San Francisco",
      "state": "California",
      "country": "United States of America",
      "lat": 37.7645358,
      "lng": -122.4730327,
      "name": "App Academy",
      "description": "Place where web developers are created",
      "price": 123,
      "length": 49
      "year": 2019
      "createdAt": "2021-11-19 20:39:36",
      "updatedAt": "2021-11-19 20:39:36"
      "YachtImages": [
        {
          "id": 1,
          "url": "image url",
          "preview": true
        },
        {
          "id": 2,
          "url": "image url",
          "preview": false
        }
      ],
      "Owner": {
        "id": 1,
        "firstName": "Nick",
        "lastName": "Doe"
      }
    }
    ```
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request", 
      "errors": {
        "address": "Street address is required",
        "city": "City is required",
        "state": "State is required",
        "country": "Country is required",
        "name": "Name must be less than 50 characters",
        "description": "Description is required",
        "price": "Price  must be a positive number"
        "length": "length is required"
        "year": "year is required"
      }
    }
    ```

## Add an Image to a Yacht based on the yacht's id

Create and return a new image for a yacht specified by id.

- Require Authentication: true
- Require proper authorization: yacht must belong to the current user
- Request

  - Method: POST
  - URL: /api/yachts/:yachtId/images
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "url": "image url",
      "preview": true
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "url": "image url",
      "preview": true
    }
    ```

- Error response: Couldn't find a Spot with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Spot couldn't be found"
    }
    ```

### Edit a Yacht

Updates and returns an existing spot.

- Require Authentication: true
- Require proper authorization: Yacht must belong to the current user
- Request

  - Method: PUT
  - URL: /api/yachts/:yachtId
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
     
      "address": "133 collins ave",
      "city": "Miami",
      "state": "Florida",
      "country": "United States of America",
      "lat": 37.7645358,
      "lng": -122.4730327,
      "name": "App Academy",
      "description": "Cool yacht",
      "price": 123
      "length": 43,
      "year": "2020"
    }
    ```

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "id": 1,
      "ownerId": 1,
         "address": "133 collins ave",
      "city": "Miami",
      "state": "Florida",
      "country": "United States of America",
      "lat": 37.7645358,
      "lng": -122.4730327,
      "name": "App Academy",
      "description": "Cool yacht",
      "price": 123
      "length": 43,
      "year": "2020"
      
    }
    ```

- Error Response: Body validation errors

  - Status Code: 400
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Bad Request", 
      "errors": {
        "address": "Street address is required",
        "city": "City is required",
        "state": "State is required",
        "country": "Country is required",
        "lat": "Latitude must be within -90 and 90",
        "lng": "Longitude must be within -180 and 180",
        "name": "Name must be less than 50 characters",
        "description": "Description is required",
        "price": "Price per day must be a positive number"
        "year" : "year must be in range of 1800-3000"
        "length": "length must be a positive number"
      }
    }
    ```

- Error response: Couldn't find a yacht with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Yacht couldn't be found"
    }
    ```

### Delete a Yacht

Deletes an existing spot.

- Require Authentication: true
- Require proper authorization: YAcht must belong to the current user
- Request

  - Method: DELETE
  - URL: /api/yachts/:yachtId
  - Body: none

- Successful Response

  - Status Code: 200
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Successfully deleted"
    }
    ```

- Error response: Couldn't find a Yacht with the specified id

  - Status Code: 404
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "message": "Yacht couldn't be found"
    }
    ```




