# Frontend Routes
### Landing/Home Page
   `/`
### Login Page
   `/login`
### Signup Page
   `/signup`
### All entries
   `/entries`
### entry details
   `/entries/:entriesId`
### Create new entry
   `/entries/new`
### edit entry
   `/entries/:entriesId/edit`
### All Activities Page
   `/activities`
### All Levels Page
   `/levels`

# Backend 
## Session/User
### Login User
- **Request:**
  * **Method:** POST
  * **URL:** `/api/session`
  * **Headers:**
    * Content-Type: application/json
  * **Body:**

    ```json
    {
      "email": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

- **Successful Response:**
  * **Status Code:** 200
  * **Headers:**
    * Content-Type: application/json
  * **Body:**

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
      }
    }
    ```

- **Error Response:** Invalid credentials
  * **Status Code:** 401
  * **Headers:**
    * Content-Type: application/json
  * **Body:**

    ```json
    {
     "title": "Login failed",
    "message": "Invalid credentials",
    "errors": {
        "credentials": "Invalid credentials"
    },
    }
    ```

- **Error response:** Body validation errors
  * **Status Code:** 400
  * **Headers:**
    * Content-Type: application/json
  * **Body:**

    ```json
    {
      "title": "Validation error",
      "message": "Validation error",
      "errors": {
        "email": "Email is required",
        "password": "Password is required"
    },
    }
    ```


### Restore User
     - **Request:**
  * **Method:** GET
  * **URL:** `/api/session`
  * **Body:** none

- **Successful Response:** when there is a logged in user
  * **Status Code:** 200
  * **Headers:**
    * Content-Type: application/json
  * **Body:**

    ```json
    {
      "user": {
        "id": 1,
        "firstName": "John",
        "lastName": "Smith",
        "email": "john.smith@gmail.com",
      }
    }
    ```

- **Successful Response:** when there is no logged in user
  * **Status Code:** 200
  * **Headers:**
    * Content-Type: application/json
  * **Body:**

    ```json
    {
      "user": null
    }
    ```

### Sign up User
   POST `/api/users`

### Logout User
   DELETE `/api/session`

## Entries
### Get all entries for a User
   GET `/api/users/:userId/entries`

### Get all entries for today for a user
   GET `/api/users/:userId/today`

### Get an entry by id
   GET `/api/entries/:entriesId`

### Create a new entry
   POST `/api/entries`

### edit an entry
   PUT `/api/entries/:entriesId`

### Delete an entry
   DELETE `/api/entries/:entriesId`

## Icons
### Get all icons
   GET `/api/icons`

## Activities
### Get all activities
   GET `/api/activities`

### Create a new activity 
   POST `/api/activities`

### Edit an activity
   PUT `/api/activities/:activityId`

### Delete an activity
   DELETE `/api/activities/:activityId`

## Levels
### Get all levels
   GET `/api/levels`

### Create a new level
   POST `/api/levels`

### Edit an level
   PUT `/api/levels/:levelId`

### Delete an level
   DELETE `/api/levels/:levelId`