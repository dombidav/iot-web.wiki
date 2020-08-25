### I. List all the devices from the database (GET): 
http://iot-web.test/api/device

#### Response:

```json
{
    "data": [
        {
            "_id": "5f3b9d2f8935000019000572",
            "name": "Quis ut enim.",
            "category": "lock",
            "timeout": 11,
            "updated_at": "2020-08-18T09:19:43.972000Z",
            "created_at": "2020-08-18T09:19:43.972000Z",
            "aliveUntil": "2020-08-24T09:42:16.979360Z",
            "isAlive": false
        },
        {
            "_id": "5f3b9d2f8935000019000575",
            "name": "Ullam omnis.",
            "category": "lock",
            "timeout": 28,
            "updated_at": "2020-08-18T09:19:43.974000Z",
            "created_at": "2020-08-18T09:19:43.974000Z",
            "aliveUntil": "2020-08-24T09:41:59.979989Z",
            "isAlive": false
        },
        {
            "_id": "5f3b9d2f8935000019000576",
            "name": "Sunt aut nostrum et.",
            "category": "lock",
            "timeout": 8,
            "updated_at": "2020-08-18T09:19:43.974000Z",
            "created_at": "2020-08-18T09:19:43.974000Z",
            "aliveUntil": "2020-08-24T09:42:19.980179Z",
            "isAlive": false
        },
     { } 
 ]
}
```
### II. List all the devices with the given parameter(s) (GET):
http://iot-web.test/api/device?name=ut

#### Response:

```json
{
    "data": [
        {
            "_id": "5f3b9d2f8935000019000572",
            "name": "Quis ut enim.",
            "category": "lock",
            "timeout": 11,
            "updated_at": "2020-08-18T09:19:43.972000Z",
            "created_at": "2020-08-18T09:19:43.972000Z",
            "aliveUntil": "2020-08-24T09:41:23.113250Z",
            "isAlive": false
        },
        {
            "_id": "5f3b9d2f8935000019000576",
            "name": "Sunt aut nostrum et.",
            "category": "lock",
            "timeout": 8,
            "updated_at": "2020-08-18T09:19:43.974000Z",
            "created_at": "2020-08-18T09:19:43.974000Z",
            "aliveUntil": "2020-08-24T09:41:26.113483Z",
            "isAlive": false
        }
    ]
}
```

### III. Get a device from the database by its Id (GET):
http://iot-web.test/api/device/5f311667f82c0000b0007265

#### Response:

```json
{
    "data": {
        "_id": "5f311667f82c0000b0007265",
        "name": "Eos accusantium et.",
        "category": "fan",
        "updated_at": "2020-08-10T09:41:59.809000Z",
        "created_at": "2020-08-10T09:41:59.809000Z"
    }
}
```

### IV. Add a new device to the database (POST):
http://iot-web.test/api/device

#### Request:

```json
{ 
"name" : "A new device", 
"category" : "other" 
}
````

#### Response:

```json
{
    "data": {
        "name": "A new device",
        "category": "other",
        "updated_at": "2020-08-10T09:21:52.613000Z",
        "created_at": "2020-08-10T09:21:52.613000Z",
        "_id": "5f3111b0301c0000270018d5"
    }
}
```

### V. Edit existing device by its Id (PUT):
http://iot-web.test/api/device/5f311667f82c0000b0007252

#### Request:

```json
{
 "name" : "An updated name",
 "category" : "fan" 
}
```

#### Response:

```json
{
    "data": {
        "_id": "5f311667f82c0000b0007252",
        "name": "An updated name",
        "category": "fan",
        "updated_at": "2020-08-10T09:22:19.131000Z",
        "created_at": "2020-08-10T09:21:52.613000Z"
    }
}
```

### VI. Delete the device with the given Id from the database (DELETE):
http://iot-web.test/api/device/5f439e2e15720000f5001cfd

#### Response:
```json
{
    "data": {
        "_id": "5f439e2e15720000f5001cfd",
        "name": "Nemo fuga culpa vel.",
        "category": "other",
        "timeout": 9,
        "updated_at": "2020-08-24T11:02:06.238000Z",
        "created_at": "2020-08-24T11:02:06.238000Z",
        "aliveUntil": "2020-08-25T09:17:29.385284Z",
        "isAlive": false
    }
}
```
