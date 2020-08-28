### I. List all the workers from the database (GET): 
 http://iot-web.test/api/worker

#### Response:

```json
{
    "data": [
        {
            "_id": "5f2d4c6e854500001a00609e",
            "name": "Deckow",
            "worker_rfid": "0502609191974420",
            "updated_at": "2020-08-07T12:43:26.390000Z",
            "created_at": "2020-08-07T12:43:26.390000Z",
            "worker_group_ids": [
                "5f2d4c6e854500001a0060c1",
                "5f2d4c6e854500001a0060c4",
                "5f2d4c6e854500001a0060cb",
                "5f2d4c6e854500001a0060ce",
                "5f2d4c6e854500001a0060d3",
                "5f2d4c6e854500001a0060d7",
                "5f2d4c6e854500001a0060d9",
                "5f2d4c6e854500001a0060bd"
            ]
        },
   { }
 ]
 }
```
### II. List all workers with the given parameter(s) (GET):
http://iot-web.test/api/worker?name=Corwin

#### Response:

```json
{
  "data": [
        {
            "_id": "5f3b9d2f8935000019000590",
            "name": "Corwin",
            "worker_rfid": "1423479731611073",
            "updated_at": "2020-08-18T09:19:43.986000Z",
            "created_at": "2020-08-18T09:19:43.986000Z",
            "group_ids": [
                "5f3b9d2f89350000190005af",
                "5f3b9d3089350000190005bd",
                "5f3b9d3089350000190005c1",
                "5f3b9d3089350000190005c2",
                "5f3b9d3089350000190005c4",
                "5f3b9d3089350000190005c8"
            ]
        }
    ]
}
```

### III. Get a worker from the database by its Id (GET):
http://iot-web.test/api/worker/5f311667f82c0000b000726e

#### Response:

```json
{
    "data": {
        "_id": "5f311667f82c0000b000726e",
        "name": "Larson",
        "worker_rfid": "8699816395477568",
        "updated_at": "2020-08-10T09:41:59.813000Z",
        "created_at": "2020-08-10T09:41:59.813000Z",
        "group_ids": [
            "5f31313d832e00009c002c19"
        ]
    }
}
```

### IV. Add a new worker to the database (POST):
http://iot-web.test/api/worker

#### Request:

```json
{ 
"name" : "Xy", 
"worker_rfid" : "0000000000000000"
}
```

#### Response:

```json
{
    "data": {
        "name": "Someone",
        "worker_rfid": "0000000000000000",
        "updated_at": "2020-08-28T08:35:20.526000Z",
        "created_at": "2020-08-28T08:35:20.526000Z",
        "_id": "5f48c1c8bf790000fc00705d"
    }
}
```

### V. Edit existing worker by its Id (PUT):
http://iot-web.test/api/worker/5f310cc4301c0000270018d3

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
        "_id": "5f310cc4301c0000270018d3",
        "name": "Updated name",
        "worker_rfid": 0000000000000000,
        "updated_at": "2020-08-10T09:02:10.742000Z",
        "created_at": "2020-08-10T09:00:52.603000Z"
    }
}
```

### VI. Delete the worker with the given Id from the database (DELETE):
http://iot-web.test/api/worker/5f2d4c6e854500001a0060a0

#### Response:

```json
{
    "data": {
        "_id": "5f2d4c6e854500001a0060a0",
        "name": "Jones",
        "worker_rfid": "4281694829719245",
        "updated_at": "2020-08-07T12:43:26.391000Z",
        "created_at": "2020-08-07T12:43:26.391000Z",
        "worker_group_ids": [
            "5f2d4c6e854500001a0060c7",
            "5f2d4c6e854500001a0060d0",
            "5f2d4c6e854500001a0060d5"
        ]
    }
}
```