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
- **Request:**
  * **Method:** POST
  * **URL:** `/api/users`
  * **Headers:**
    * Content-Type: application/json
  * **Body:**

    ```json
    {
      "firstName": "John",
      "lastName": "Smith",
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

- **Error response:** User already exists with the specified email
  * **Status Code:** 500
  * **Headers:**
    * Content-Type: application/json
  * **Body:**

    ```json
    {
      "title": "User already exists",
      "message": "User already exists",
      "errors": {
        "email": "User with that email already exists"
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
        "firstName": "First Name is required" || "Name must be at least 2 characters long." || "Name cannot be longer than 30 characters.",
        "lastName": "Last Name is required" || "Name must be at least 2 characters long." || "Name cannot be longer than 75 characters.",
        "email": "Email is required" || "Please provide a valid email.",
        "password": "Password is required" || "Password must be at least 6 characters."
    },
    }
    ```


### Logout User
- **Purpose:** Log out user
- **Require Authentication:** false
- **Request:**
  * **Method:** DELETE
  * **URL:** `/api/session`
  * **Headers:** none
  * **Body:** none

- **Successful Response:**
  * **Status Code:** 200
  * **Headers:**
    * Content-Type: application/json
  * **Body:**

    ```json
    {
      "message": "success"
    }
    ```

## Entries
### Get all entries for a User
- **Purpose:** Returns all of a user entries.
- **Require Authentication:** true
- *Require proper authorization*
- **Request:**
  * **Method:** GET
  * **URL:** `/api/users/:userId/entries`
  * **Body:** none

- **Successful Response:**
  * **Status Code:** 200
  * **Headers:**
    * Content-Type: application/json
  * **Body:**

    ```json
    [
      {
        "EntryActivities": [
          { "entryId": 33, "activityId": 18 },
          { "entryId": 33, "activityId": 19 },
          { "entryId": 33, "activityId": 24 },
          { "entryId": 33, "activityId": 27 },
          { "entryId": 33, "activityId": 28 },
          { "entryId": 33, "activityId": 31 },
          { "entryId": 33, "activityId": 32 }
        ],
        "EntryLevels": [
          { "entryId": 33, "levelId": 6, "rating": 4, "createdAt": "2024-09-03T02:14:33.714Z" },
          { "entryId": 33, "levelId": 7, "rating": 4, "createdAt": "2024-09-03T02:14:33.714Z" },
          { "entryId": 33, "levelId": 8, "rating": 4, "createdAt": "2024-09-03T02:14:33.714Z" },
          { "entryId": 33, "levelId": 9, "rating": 4, "createdAt": "2024-09-03T02:14:33.714Z" },
          { "entryId": 33, "levelId": 10, "rating": 3, "createdAt": "2024-09-03T02:14:33.714Z" }
        ],
        "date": "Monday, Sep 2",
        "datetime": "2024-09-03T02:13:00.000Z",
        "iconId": 9,
        "id": 33,
        "mood": "Okay",
        "note": "Had an amazing dinner with Ben. Feeling lucky to have such a supportive partner.",
        "overallMood": 3,
        "time": "7:13 PM",
        "userId": 4
      },
    ]
    ```

### Get all entries for today for a user
- **Purpose:** Returns all of a user's entries for the current day.
- **Require Authentication:** true
- *Require proper authorization*
- **Request:**
  * Method: GET
  * URL: `/api/users/:userId/today`
  * Body: none

- **Successful Response:**
  * **Status Code:** 200
  * **Headers:**
    * Content-Type: application/json
  * **Body:**

    ```json
    [
      {
        "EntryActivities": [
          { "entryId": 33, "activityId": 18 },
          { "entryId": 33, "activityId": 19 },
        ],
        "EntryLevels": [
          { "entryId": 33, "levelId": 6, "rating": 4, "createdAt": "2024-09-03T02:14:33.714Z" },
          { "entryId": 33, "levelId": 7, "rating": 4, "createdAt": "2024-09-03T02:14:33.714Z" },
        ],
        "date": "Monday, Sep 2",
        "datetime": "2024-09-03T02:13:00.000Z",
        "iconId": 9,
        "id": 33,
        "mood": "Okay",
        "note": "Had an amazing dinner with Ben. Feeling lucky to have such a supportive partner.",
        "overallMood": 3,
        "time": "7:13 PM",
        "userId": 4
      },
    ]
    ```

### Get an entry by id
- **Purpose:** Returns an entry by entry id.
- **Require Authentication:** true
- *Require proper authorization*
- **Request:**
  * Method: GET
  * URL: `/api/entries/:entriesId`
  * Body: none

- **Successful Response:**
  * **Status Code:** 200
  * **Headers:**
    * Content-Type: application/json
  * **Body:**

    ```json
      {
        "EntryActivities": [
          { "entryId": 33, "activityId": 18 },
          { "entryId": 33, "activityId": 19 },
        ],
        "EntryLevels": [
          { "entryId": 33, "levelId": 6, "rating": 4, "createdAt": "2024-09-03T02:14:33.714Z" },
          { "entryId": 33, "levelId": 7, "rating": 4, "createdAt": "2024-09-03T02:14:33.714Z" },
        ],
        "date": "Monday, Sep 2",
        "datetime": "2024-09-03T02:13:00.000Z",
        "iconId": 9,
        "id": 33,
        "mood": "Okay",
        "note": "Had an amazing dinner with Ben. Feeling lucky to have such a supportive partner.",
        "overallMood": 3,
        "time": "7:13 PM",
        "userId": 4
      }
    ```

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