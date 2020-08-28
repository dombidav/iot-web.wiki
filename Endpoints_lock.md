### I. List all the locks from the database (GET): 
http://iot-web.test/api/lock

#### Response:

```json
{
    "data": [
        {
            "_id": "5f48b7f663640000df0080c6",
            "name": "Illo suscipit quis.",
            "device_id": "DJtZaCkXvCrGP3YN",
            "status": "Operational",
            "timeout": 13,
            "updated_at": "2020-08-28T07:53:26.026000Z",
            "created_at": "2020-08-28T07:53:26.026000Z",
            "group_ids": [
                "5f48b7f563640000df00802b",
                "5f48b7f563640000df008030",
                "5f48b7f563640000df008037",
                "5f48b7f563640000df00803e",
                "5f48b7f563640000df008042",
                "5f48b7f563640000df008043"
            ],
            "aliveUntil": "2020-08-28T08:08:50.969884Z",
            "isAlive": false
        },
        {
            "_id": "5f48b7f663640000df0080c7",
            "name": "Itaque quis atque.",
            "device_id": "ISj4NSuF3W5M9BuN",
            "status": "Operational",
            "timeout": 15,
            "updated_at": "2020-08-28T07:53:26.026000Z",
            "created_at": "2020-08-28T07:53:26.026000Z",
            "group_ids": [
                "5f48b7f563640000df008026",
                "5f48b7f563640000df008028",
                "5f48b7f563640000df00802a",
                "5f48b7f563640000df00802c",
                "5f48b7f563640000df008030",
                "5f48b7f563640000df008037",
                "5f48b7f563640000df008038",
                "5f48b7f563640000df00803a",
                "5f48b7f563640000df00803f"
            ],
            "aliveUntil": "2020-08-28T08:08:48.970129Z",
            "isAlive": false
        },
   { }
 ]
}
```

### II. List all the lock with the given parameter(s) (GET):
http://iot-web.test/api/lock?timeout=20

#### Response:

```json
{
    "data": [
        {
            "_id": "5f48b7f663640000df0080c9",
            "name": "Dolores sit.",
            "device_id": "rubj8q7wbAVp5we7",
            "status": "Operational",
            "timeout": 20,
            "updated_at": "2020-08-28T07:53:26.027000Z",
            "created_at": "2020-08-28T07:53:26.027000Z",
            "group_ids": [
                "5f48b7f563640000df008026",
                "5f48b7f563640000df008028",
                "5f48b7f563640000df008029",
                "5f48b7f563640000df00802e",
                "5f48b7f563640000df00802f",
                "5f48b7f563640000df008030",
                "5f48b7f563640000df008034",
                "5f48b7f563640000df00803d",
                "5f48b7f563640000df008040",
                "5f48b7f563640000df008041",
                "5f48b7f563640000df008042"
            ],
            "aliveUntil": "2020-08-28T08:11:09.419811Z",
            "isAlive": false
        }
    ]
}
```

### III. Get a lock from the database by its Id (GET):
http://iot-web.test/api/lock/DJtZaCkXvCrGP3YN

#### Response:

```json
{
    "data": {
        "_id": "5f48b7f663640000df0080c6",
        "name": "Illo suscipit quis.",
        "device_id": "DJtZaCkXvCrGP3YN",
        "status": "Operational",
        "timeout": 13,
        "updated_at": "2020-08-28T07:53:26.026000Z",
        "created_at": "2020-08-28T07:53:26.026000Z",
        "group_ids": [
            "5f48b7f563640000df00802b",
            "5f48b7f563640000df008030",
            "5f48b7f563640000df008037",
            "5f48b7f563640000df00803e",
            "5f48b7f563640000df008042",
            "5f48b7f563640000df008043"
        ],
        "aliveUntil": "2020-08-28T08:09:10.850526Z",
        "isAlive": false
    }
}
```


### IV. Add a new lock to the database (POST):
http://iot-web.test/api/lock

#### Request:

{
    "device_id" : "ISj4NSuF3W5M9BuX"
}
```

#### Response:

```json
{
    "data": {
        "device_id": "ISj4NSuF3W5M9BuX",
        "name": "A4YO3AzhCCcWuJWT",
        "status": "Operational",
        "updated_at": "2020-08-28T08:30:45.484000Z",
        "created_at": "2020-08-28T08:30:45.484000Z",
        "_id": "5f48c0b5bf790000fc00705b",
        "aliveUntil": "2020-08-28T08:30:15.494523Z",
        "isAlive": true
    }
}
```

### V. Edit existing lock by its Id (PUT):
http://iot-web.test/api/lock/DJtZaCkXvCrGP3YN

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
        "_id": "5f48b7f663640000df0080c6",
        "name": "Updated name",
        "device_id": "DJtZaCkXvCrGP3YN",
        "status": "Operational",
        "timeout": 13,
        "updated_at": "2020-08-28T08:23:52.048000Z",
        "created_at": "2020-08-28T07:53:26.026000Z",
        "group_ids": [
            "5f48b7f563640000df00802b",
            "5f48b7f563640000df008030",
            "5f48b7f563640000df008037",
            "5f48b7f563640000df00803e",
            "5f48b7f563640000df008042",
            "5f48b7f563640000df008043"
        ],
        "aliveUntil": "2020-08-28T08:23:39.058126Z",
        "isAlive": true
    }
}
```

### VI. Delete the lock with the given Id from the database (DELETE):
http://iot-web.test/api/lock/ISj4NSuF3W5M9BuN

#### Response:

```json
{
    "data": {
        "_id": "5f48b7f663640000df0080c7",
        "name": "Itaque quis atque.",
        "device_id": "ISj4NSuF3W5M9BuN",
        "status": "Operational",
        "timeout": 15,
        "updated_at": "2020-08-28T07:53:26.026000Z",
        "created_at": "2020-08-28T07:53:26.026000Z",
        "group_ids": [
            "5f48b7f563640000df008026",
            "5f48b7f563640000df008028",
            "5f48b7f563640000df00802a",
            "5f48b7f563640000df00802c",
            "5f48b7f563640000df008030",
            "5f48b7f563640000df008037",
            "5f48b7f563640000df008038",
            "5f48b7f563640000df00803a",
            "5f48b7f563640000df00803f"
        ],
        "aliveUntil": "2020-08-28T08:22:20.318247Z",
        "isAlive": false
    }
}
```