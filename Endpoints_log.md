### I. List all the logs from the database (GET): 
http://iot-web.test/api/log

#### Response:

```json
 "data": [
        {
            "_id": "5f2d4c6e854500001a0060da",
            "person_id": "5f2d4c6e854500001a0060b2",
            "subject_id": "5f2d4c6e854500001a006082",
            "description": "Ut aut possimus et aut officia. Unde molestias vel natus quaerat error corporis.",
            "model": 4,
            "updated_at": "2020-08-07T12:43:26.534000Z",
            "created_at": "2020-08-07T12:43:26.534000Z"
        },
    { }
  ]
}
```
 
### II. Get a log from the database by its Id (GET):
http://iot-web.test/api/log/5f2d4c6e854500001a0060da

#### Response:

```json
{
    "data": {
        "_id": "5f2d4c6e854500001a0060da",
        "person_id": "5f2d4c6e854500001a0060b2",
        "subject_id": "5f2d4c6e854500001a006082",
        "description": "Ut aut possimus et aut officia. Unde molestias vel natus quaerat error corporis.",
        "model": 4,
        "updated_at": "2020-08-07T12:43:26.534000Z",
        "created_at": "2020-08-07T12:43:26.534000Z"
    }
}
```

### III. Add a new log to the database (POST):
http://iot-web.test/api/log

#### Request:

```json
{
   "person_id": "5f2d1a127f1b0000880023c0",
   "subject_id" : "5f2d1a127f1b0000880023a5",
   "description" : "This is a description",
   "model": "8"
}
```

#### Response:

```json
{
    "data": {
        "person_id": "5f2d1a127f1b0000880023c0",
        "subject_id": "5f2d1a127f1b0000880023a5",
        "description": "This is a description",
        "model": "8",
        "updated_at": "2020-08-10T09:28:05.656000Z",
        "created_at": "2020-08-10T09:28:05.656000Z",
        "_id": "5f311325301c0000270018d6"
    }
}
```


### IV. Edit existing log by its Id (PUT):
http://iot-web.test/api/log/5f311325301c0000270018d6

#### Request:

```json
{
    "person_id": "5f2d1a127f1b000000000000",
    "subject_id" : "5f2d1a127f1b000000000000",
    "description" : "This is an updated description",
    "model": "1"
}
```

#### Response:

```json
{
    "data": {
        "_id": "5f311325301c0000270018d6",
        "person_id": "5f2d1a127f1b000000000000",
        "subject_id": "5f2d1a127f1b000000000000",
        "description": "This is an updated description",
        "model": "1",
        "updated_at": "2020-08-10T09:28:39.048000Z",
        "created_at": "2020-08-10T09:28:05.656000Z"
    }
}
```


### V. Delete the log with the given Id from the database (DELETE):
http://iot-web.test/api/log/5f311325301c0000270018d6

#### Response:

"Log deleted"