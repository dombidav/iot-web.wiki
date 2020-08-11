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

### II. Get a lock from the database by its Id (GET):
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


### III. Add a new lock to the database (POST):
http://iot-web.test/api/lock

#### Request:

```json
{
 "name" : "A new lock" 
}
```

#### Response:

```json
{
    "data": {
        "name": "A new lock",
        "updated_at": "2020-08-10T09:11:14.620000Z",
        "created_at": "2020-08-10T09:11:14.620000Z",
        "_id": "5f310f32301c0000270018d4"
    }
}
```

### IV. Edit existing lock by its Id (PUT):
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

### V. Delete the lock with the given Id from the database (DELETE):
http://iot-web.test/api/lock/5f2d4c6e854500001a00615f

#### Response:

"Lock deleted."