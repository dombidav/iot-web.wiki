### I. List all the worker groups from the database (GET): 
http://iot-web.test/api/workergroup

#### Response:

```json
 "data": [
        {
            "_id": "5f31313d832e00009c002bfc",
            "name": "Et ea iure culpa.",
            "updated_at": "2020-08-10T11:36:29.411000Z",
            "created_at": "2020-08-10T11:36:29.411000Z",
            "worker_ids": [
                "5f3116d867080000b60057f1"
            ],
            "lock_ids": [
                "5f31313d832e00009c002cb7"
            ]
        },
       { }
  ]
}
```
 
### II. Get a worker group from the database by its Id (GET):
http://iot-web.test/api/workergroup/5f2d1a127f1b0000880023de

#### Response:

### III. Add a new worker group to the database (POST):
http://iot-web.test/api/workergroup

#### Request:

```json
{
    "name" : "New group"
}
```

#### Response:

```json
{
    "data": {
        "name": "New group",
        "updated_at": "2020-08-10T11:40:53.510000Z",
        "created_at": "2020-08-10T11:40:53.510000Z",
        "_id": "5f313245b652000072000bc2"
    }
}
```

### IV. Edit existing worker group by its Id (PUT):
http://iot-web.test/api/workergroup/5f3132cfb652000072000bc3

#### Request:

```json
{
    "name" : "Updated name"
}
```
#### Response:

```json
{
    "data": {
        "name": "Updated name",
        "updated_at": "2020-08-10T11:43:11.202000Z",
        "created_at": "2020-08-10T11:43:11.202000Z",
        "_id": "5f3132cfb652000072000bc3"
    }
}
´´

### V. Delete the worker group with the given Id from the database (DELETE):
http://iot-web.test/api/workergroup/5f3132cfb652000072000bc3

### VI. Add a lock to a worker group (POST):
http://iot-web.test/api/authorize/lock

#### Request:
```json
{
    "lock_id" : "5f2d4c6e854500001a00615c",
    "workergroup_id" : "5f2d4c6e854500001a0060bd"
}
```

### VII. Add a worker to a worker group (POST):
http://iot-web.test/api/authorize/worker

#### Request:

```json
{
    "worker_id" : "5f2d4c6e854500001a00609e",
    "workergroup_id" : "5f2d4c6e854500001a0060bd"
}
```