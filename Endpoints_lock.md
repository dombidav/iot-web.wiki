### I. List all the locks from the database (GET): 
http://iot-web.test/api/lock

#### Response:

```json
{
    "data": [
        {
            "_id": "5f439e2e15720000f5001dd8",
            "name": "Magnam tempora ea.",
            "status": "Operational",
            "timeout": 10,
            "updated_at": "2020-08-24T11:02:06.439000Z",
            "created_at": "2020-08-24T11:02:06.439000Z",
            "group_ids": [
                "5f439e2e15720000f5001d36",
                "5f439e2e15720000f5001d37",
                "5f439e2e15720000f5001d38",
                "5f439e2e15720000f5001d39",
                "5f439e2e15720000f5001d3b",
                "5f439e2e15720000f5001d41",
                "5f439e2e15720000f5001d49"
            ],
            "aliveUntil": "2020-08-25T09:14:00.234093Z",
            "isAlive": false
        },
        {
            "_id": "5f439e2e15720000f5001dda",
            "name": "Quis beatae ipsa ad.",
            "status": "Operational",
            "timeout": 7,
            "updated_at": "2020-08-24T11:02:06.440000Z",
            "created_at": "2020-08-24T11:02:06.440000Z",
            "group_ids": [
                "5f439e2e15720000f5001d38",
                "5f439e2e15720000f5001d3b",
                "5f439e2e15720000f5001d3f",
                "5f439e2e15720000f5001d41",
                "5f439e2e15720000f5001d46",
                "5f439e2e15720000f5001d51",
                "5f439e2e15720000f5001d53"
            ],
            "aliveUntil": "2020-08-25T09:14:03.234538Z",
            "isAlive": false
        },
        {
            "_id": "5f439e2e15720000f5001ddb",
            "name": "Doloremque quo eos.",
            "status": "Operational",
            "timeout": 10,
            "updated_at": "2020-08-24T11:02:06.440000Z",
            "created_at": "2020-08-24T11:02:06.440000Z",
            "group_ids": [
                "5f439e2e15720000f5001d36",
                "5f439e2e15720000f5001d39",
                "5f439e2e15720000f5001d3c",
                "5f439e2e15720000f5001d3f",
                "5f439e2e15720000f5001d44",
                "5f439e2e15720000f5001d48",
                "5f439e2e15720000f5001d4b",
                "5f439e2e15720000f5001d4c",
                "5f439e2e15720000f5001d4d"
            ],
            "aliveUntil": "2020-08-25T09:14:00.234753Z",
            "isAlive": false
        },
       { }
   ]
}
```

### II. List all the lock with the given parameter(s) (GET):
http://iot-web.test/api/lock?timeout=25

#### Response:

```json
{
    "data": [
        {
            "_id": "5f3b9d308935000019000651",
            "name": "Molestias aut nihil.",
            "status": "Operational",
            "timeout": 25,
            "updated_at": "2020-08-18T09:19:44.180000Z",
            "created_at": "2020-08-18T09:19:44.180000Z",
            "group_ids": [
                "5f3b9d2f89350000190005b2",
                "5f3b9d3089350000190005b7",
                "5f3b9d3089350000190005b8",
                "5f3b9d3089350000190005bc",
                "5f3b9d3089350000190005bf",
                "5f3b9d3089350000190005c6",
                "5f3b9d3089350000190005ca",
                "5f3b9d3089350000190005cb"
            ],
            "aliveUntil": "2020-08-24T09:38:27.791052Z",
            "isAlive": false
        },
        {
            "_id": "5f3b9d308935000019000665",
            "name": "Earum nostrum illum.",
            "status": "Operational",
            "timeout": 25,
            "updated_at": "2020-08-18T09:19:44.186000Z",
            "created_at": "2020-08-18T09:19:44.186000Z",
            "group_ids": [
                "5f3b9d2f89350000190005ae",
                "5f3b9d2f89350000190005b1",
                "5f3b9d2f89350000190005b2",
                "5f3b9d2f89350000190005b3",
                "5f3b9d3089350000190005bf",
                "5f3b9d3089350000190005c0",
                "5f3b9d3089350000190005c6"
            ],
            "aliveUntil": "2020-08-24T09:38:27.791311Z",
            "isAlive": false
        }
    ]
}
```

### III. Get a lock from the database by its Id (GET):
http://iot-web.test/api/lock/5f439e2e15720000f5001ddd

#### Response:

```json
{
    "data": {
        "_id": "5f439e2e15720000f5001ddd",
        "name": "Sint quaerat vero.",
        "status": "Operational",
        "timeout": 1,
        "updated_at": "2020-08-24T11:02:06.441000Z",
        "created_at": "2020-08-24T11:02:06.441000Z",
        "group_ids": [
            "5f439e2e15720000f5001d3c",
            "5f439e2e15720000f5001d40",
            "5f439e2e15720000f5001d45",
            "5f439e2e15720000f5001d4a"
        ],
        "aliveUntil": "2020-08-25T09:15:27.543195Z",
        "isAlive": false
    }
}
```


### IV. Add a new lock to the database (POST):
http://iot-web.test/api/lock

#### Request:

```json
{
    "name" : "A new lock",
    "category": "other"
}
```

#### Response:

```json
{
    "data": {
        "name": "A new lock",
        "status": null,
        "updated_at": "2020-08-25T09:09:36.352000Z",
        "created_at": "2020-08-25T09:09:36.352000Z",
        "_id": "5f44d550c63d000073004dfe",
        "aliveUntil": "2020-08-25T09:09:06.364079Z",
        "isAlive": true
    }
}
```

### V. Edit existing lock by its Id (PUT):
http://iot-web.test/api/lock/5f439e2e15720000f5001ddd

#### Request:

```json
{ 
"name": "Updated name" 
}
```

#### Response:

```json
{
    "data": {
        "_id": "5f439e2e15720000f5001ddd",
        "name": "Updated name",
        "status": "Operational",
        "timeout": 1,
        "updated_at": "2020-08-25T09:16:11.400000Z",
        "created_at": "2020-08-24T11:02:06.441000Z",
        "group_ids": [
            "5f439e2e15720000f5001d3c",
            "5f439e2e15720000f5001d40",
            "5f439e2e15720000f5001d45",
            "5f439e2e15720000f5001d4a"
        ],
        "aliveUntil": "2020-08-25T09:16:10.408918Z",
        "isAlive": true
    }
}
```

### VI. Delete the lock with the given Id from the database (DELETE):
http://iot-web.test/api/lock/5f44d550c63d000073004dfe

#### Response:

```json
{
    "data": {
        "_id": "5f44d550c63d000073004dfe",
        "name": "A new lock",
        "status": null,
        "updated_at": "2020-08-25T09:09:36.352000Z",
        "created_at": "2020-08-25T09:09:36.352000Z",
        "aliveUntil": "2020-08-25T09:09:53.368222Z",
        "isAlive": false
    }
}
```