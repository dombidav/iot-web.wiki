### I. List all the devices from the database (GET): 
http://iot-web.test/api/device

#### Response:

```json
{
    "data": [
        {
            "_id": "5f48b7f563640000df007fea",
            "name": "Fugiat id.",
            "device_id": "2Vr4IZY2W5q9QgVQI3r8CJSTD0EjwhrA",
            "category": "other",
            "timeout": 25,
            "updated_at": "2020-08-28T07:53:25.809000Z",
            "created_at": "2020-08-28T07:53:25.809000Z",
            "aliveUntil": "2020-08-28T07:59:29.114020Z",
            "isAlive": false
        },
        {
            "_id": "5f48b7f563640000df007feb",
            "name": "Voluptas in velit.",
            "device_id": "8ruyGduE4OwzIVy877Qb2XXXXcqtjfps",
            "category": "fan",
            "timeout": 14,
            "updated_at": "2020-08-28T07:53:25.809000Z",
            "created_at": "2020-08-28T07:53:25.809000Z",
            "aliveUntil": "2020-08-28T07:59:40.114259Z",
            "isAlive": false
        },
        {
            "_id": "5f48b7f563640000df007fec",
            "name": "Aut odit tenetur.",
            "device_id": "PGV846WU8OtZBvGCfBjOHiNC8hsmcUv4",
            "category": "lock",
            "timeout": 12,
            "updated_at": "2020-08-28T07:53:25.810000Z",
            "created_at": "2020-08-28T07:53:25.810000Z",
            "aliveUntil": "2020-08-28T07:59:42.114458Z",
            "isAlive": false
        },
       { }
     ]
}
      
```
### II. List all the devices with the given parameter(s) (GET):
http://iot-web.test/api/device/?name=aut

#### Response:

```json
{
    "data": [
        {
            "_id": "5f48b7f563640000df007fec",
            "name": "Aut odit tenetur.",
            "device_id": "PGV846WU8OtZBvGCfBjOHiNC8hsmcUv4",
            "category": "lock",
            "timeout": 12,
            "updated_at": "2020-08-28T07:53:25.810000Z",
            "created_at": "2020-08-28T07:53:25.810000Z",
            "aliveUntil": "2020-08-28T08:02:56.672593Z",
            "isAlive": false
        },
        {
            "_id": "5f48b7f563640000df007fef",
            "name": "Sunt iure autem.",
            "device_id": "etmYU8Qi31wRF4AdCRr8gPw64XC8KHeq",
            "category": "other",
            "timeout": 21,
            "updated_at": "2020-08-28T07:53:25.811000Z",
            "created_at": "2020-08-28T07:53:25.811000Z",
            "aliveUntil": "2020-08-28T08:02:47.672832Z",
            "isAlive": false
        },
        {
            "_id": "5f48b7f563640000df007ff8",
            "name": "Aut itaque quis.",
            "device_id": "XEvzOIWVOcplGfHZvqqx66YBQKGgwfcX",
            "category": "fan",
            "timeout": 6,
            "updated_at": "2020-08-28T07:53:25.814000Z",
            "created_at": "2020-08-28T07:53:25.814000Z",
            "aliveUntil": "2020-08-28T08:03:02.673038Z",
            "isAlive": false
        },
        {
            "_id": "5f48b7f563640000df008002",
            "name": "Nulla aut ratione.",
            "device_id": "yR9r0MLQQL3l3ZLNNOOtWubLk8YM0hzD",
            "category": "other",
            "timeout": 25,
            "updated_at": "2020-08-28T07:53:25.819000Z",
            "created_at": "2020-08-28T07:53:25.819000Z",
            "aliveUntil": "2020-08-28T08:02:43.673233Z",
            "isAlive": false
        },
        {
            "_id": "5f48b7f563640000df008003",
            "name": "Aut vero sint vero.",
            "device_id": "VxuMZR6KMrDi62JTcxuOzjaQGoJPnjr0",
            "category": "other",
            "timeout": 0,
            "updated_at": "2020-08-28T07:53:25.819000Z",
            "created_at": "2020-08-28T07:53:25.819000Z",
            "aliveUntil": "2020-08-28T08:03:08.673427Z",
            "isAlive": false
        }
    ]
}
```

### III. Get a device from the database by its Id (GET):
http://iot-web.test/api/device/2Vr4IZY2W5q9QgVQI3r8CJSTD0EjwhrA

#### Response:

```json
{
    "data": {
        "_id": "5f48b7f563640000df007fea",
        "name": "Fugiat id.",
        "device_id": "2Vr4IZY2W5q9QgVQI3r8CJSTD0EjwhrA",
        "category": "other",
        "timeout": 25,
        "updated_at": "2020-08-28T07:53:25.809000Z",
        "created_at": "2020-08-28T07:53:25.809000Z",
        "aliveUntil": "2020-08-28T08:00:54.521403Z",
        "isAlive": false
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
        "updated_at": "2020-08-28T08:04:19.404000Z",
        "created_at": "2020-08-28T08:04:19.404000Z",
        "_id": "5f48ba83bf790000fc007052",
        "aliveUntil": "2020-08-28T08:03:49.415524Z",
        "isAlive": true
    }
}
```

### V. Edit existing device by its Id (PUT):
http://iot-web.test/api/device/etmYU8Qi31wRF4AdCRr8gPw64XC8KHeq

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
        "_id": "5f48b7f563640000df007fef",
        "name": "An updated name",
        "device_id": "etmYU8Qi31wRF4AdCRr8gPw64XC8KHeq",
        "category": "other",
        "timeout": 21,
        "updated_at": "2020-08-28T08:05:27.825000Z",
        "created_at": "2020-08-28T07:53:25.811000Z",
        "aliveUntil": "2020-08-28T08:05:06.835954Z",
        "isAlive": true
    }
}
```

### VI. Delete the device with the given Id from the database (DELETE):
http://iot-web.test/api/device/RLNum2aCrbIuo3JbK9fi0STphvwKA5xm

#### Response:
```json
{
    "data": {
        "_id": "5f48b7f563640000df007ff5",
        "name": "Fuga quis debitis.",
        "device_id": "RLNum2aCrbIuo3JbK9fi0STphvwKA5xm",
        "category": "thermometer",
        "timeout": 22,
        "updated_at": "2020-08-28T07:53:25.813000Z",
        "created_at": "2020-08-28T07:53:25.813000Z",
        "aliveUntil": "2020-08-28T08:06:19.314776Z",
        "isAlive": false
    }
}
```
