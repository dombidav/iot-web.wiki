### I. List all the locks from the database (GET): 
http://iot-web.test/api/lock

#### Response:

```json
{
    "data": [
        {
            "_id": "5f2d4c6e854500001a00615c",
            "name": "Tempora occaecati.",
            "updated_at": "2020-08-07T12:43:26.575000Z",
            "created_at": "2020-08-07T12:43:26.575000Z",
            "worker_group_ids": [
                "5f2d4c6e854500001a0060c6",
                "5f2d4c6e854500001a0060ce",
                "5f2d4c6e854500001a0060d0",
                "5f2d4c6e854500001a0060d3",
                "5f2d4c6e854500001a0060d4",
                "5f2d4c6e854500001a0060d8",
                "5f2d4c6e854500001a0060bd"
            ]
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
http://iot-web.test/api/lock/5f3116a7005100009f002441

#### Response:

```json
{
    "data": {
        "_id": "5f3116a7005100009f002441",
        "name": "Nesciunt corporis.",
        "updated_at": "2020-08-10T09:43:03.385000Z",
        "created_at": "2020-08-10T09:43:03.385000Z",
        "group_ids": [
            "5f31313d832e00009c002c05",
            "5f31313d832e00009c002c17",
            "5f31313d832e00009c002bfe"
        ]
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
http://iot-web.test/api/lock/5f3116a7005100009f002443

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
        "_id": "5f3116a7005100009f002443",
        "name": "Updated name",
        "updated_at": "2020-08-11T06:26:06.818000Z",
        "created_at": "2020-08-10T09:43:03.386000Z",
        "group_ids": [
            "5f31313d832e00009c002bff",
            "5f31313d832e00009c002c14",
            "5f31313d832e00009c002c18"
        ]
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