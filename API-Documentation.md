# Frontend Routes
### Landing Page
   `/`
### All entries
   `/entries`
### entry details
   `/entries/:entriesId`
### Create new entry
   `/entries/new`
### edit entry
   `/entries/:entriesId` (i want editing to be enable where the info in being showed. Just like editing is being unlocked. but will change to `/entries/:entriesId/edit` if necessary)


# Backend 
## Entries
### Get all entries
   GET `/api/entries`

### Get an entry by id
   GET `/api/entries/:entriesId`

### Create a new entry
   POST `/api/entries`

### edit an entry
   PUT `/api/entries/:entriesId`

### Delete an entry
   DELETE `/api/entries/:entriesId`


## Activities
### Get all activities
   GET `/api/activities`

### Create a new activity 
   POST `/api/activities`

### Edit an activity
   PUT `/api/activities/:activityId`

### Delete an activity
   DELETE `/api/activities/:activityId`

### Get all activities by entriesId
   GET `/api/entries/:entriesId/activities`

### Create a new instance of an activity by entriesId
   POST `/api/entries/:entriesId/activities`
  
### Delete a new instance of an activity by entriesId
   PUT `/api/entries/:entriesId/activities`

## Levels
### Get all levels
   GET `/api/levels`

### Create a new level
   POST `/api/levels`

### Edit an level
   PUT `/api/levels/:levelId`

### Delete an level
   DELETE `/api/levels/:levelId`

### Get all levels by entriesId
   GET `/api/entries/:entriesId/levels`

### Create a new instance of a level by entriesId
   POST `/api/entries/:entriesId/levels`

### Edit level by entry id
   PUT `/api/entries/:entriesId/levels/levelId`
  
### Delete an instance of a level by entriesId
   PUT `/api/entries/:entriesId/activities/:activityId`