### I. List all the workers from the database (GET): 
 http://iot-web.test/api/worker

#### Response:

```json
{
    "data": [
        {
            "_id": "5f2d4c6e854500001a00609e",
            "name": "Deckow",
            "RFID": "0502609191974420",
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

### II. Get a worker from the database by its Id (GET):
http://iot-web.test/api/worker/5f2d4c6e854500001a00609e

#### Response:

```json
{
    "data": {
        "_id": "5f2d4c6e854500001a00609e",
        "name": "Deckow",
        "RFID": "0502609191974420",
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
    }
}
```

### III. Add a new worker to the database (POST):
http://iot-web.test/api/worker

#### Request:

```json
{ 
"name" : "Xy", 
"rfid" : "0000000000000000"
}
```

#### Response:

```json
{
    "data": {
        "name": "Xy",
        "rfid": "0000000000000000",
        "updated_at": "2020-08-10T09:00:52.603000Z",
        "created_at": "2020-08-10T09:00:52.603000Z",
        "_id": "5f310cc4301c0000270018d3"
    }
}
```

### IV. Edit existing worker by its Id (PUT):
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
        "rfid": 0000000000000000,
        "updated_at": "2020-08-10T09:02:10.742000Z",
        "created_at": "2020-08-10T09:00:52.603000Z"
    }
}
```

### V. Delete the worker with the given Id from the database (DELETE):
http://iot-web.test/api/worker/5f2d4c6e854500001a0060a0

#### Response:

```json
{
    "data": {
        "_id": "5f2d4c6e854500001a0060a0",
        "name": "Jones",
        "RFID": "4281694829719245",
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