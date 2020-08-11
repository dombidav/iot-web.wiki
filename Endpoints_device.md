### I. List all the devices from the database (GET): 
http://iot-web.test/api/devices/fan

#### Response:

```json
{
    "data": [
        {
            "_id": "5f2d4c6e854500001a006084",
            "name": "Facilis odit amet.",
            "category": "fan",
            "updated_at": "2020-08-07T12:43:26.381000Z",
            "created_at": "2020-08-07T12:43:26.381000Z"
        },
        {
            "_id": "5f2d4c6e854500001a006085",
            "name": "Nihil corrupti non.",
            "category": "fan",
            "updated_at": "2020-08-07T12:43:26.382000Z",
            "created_at": "2020-08-07T12:43:26.382000Z"
        },
     { } 
 ]
}
```
 
### II. Get a device from the database by its Id (GET):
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

### III. Add a new device to the database (POST):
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

### IV. Edit existing device by its Id (PUT):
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

### V. Delete the device with the given Id from the database (DELETE):
http://iot-web.test/api/device/5f3111b0301c0000270018d5

#### Response:

"Device deleted."