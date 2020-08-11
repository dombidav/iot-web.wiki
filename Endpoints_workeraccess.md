### I. Add a lock to a worker group (POST):
http://iot-web.test/api/authorize/lock

#### Request:
```json
{
    "lock_id" : "5f3116a7005100009f002441",
    "workergroup_id" : "5f31313d832e00009c002bfe" 
}
```

#### Response:

```json
{
    "data": {
        "_id": "5f31313d832e00009c002bfe",
        "name": "Omnis facilis.",
        "updated_at": "2020-08-10T11:36:29.412000Z",
        "created_at": "2020-08-10T11:36:29.412000Z",
        "worker_ids": [
            "5f3116d867080000b6005805",
            "5f311667f82c0000b0007280",
            "5f31291c46510000350011d6",
            "5f312a9924000000f0005d71",
            "5f31291c46510000350011c4",
            "5f311667f82c0000b0007278",
            "5f3116a7005100009f0023b2",
            "5f311667f82c0000b000727c",
            "5f3116d867080000b60057f8",
            "5f311667f82c0000b000726f"
        ],
        "lock_ids": [
            "5f3116a7005100009f002458",
            "5f3116a7005100009f00244a",
            "5f31313d832e00009c002caf",
            "5f31313d832e00009c002ca1",
            "5f3116a7005100009f002442",
            "5f3116a7005100009f002451",
            "5f3116a7005100009f002459",
            "5f3116a7005100009f002450",
            "5f31313d832e00009c002ca4",
            "5f31313d832e00009c002ca5",
            "5f3116a7005100009f002441"
        ]
    }
}
```

### II. Add a worker to a worker group (POST):
http://iot-web.test/api/authorize/worker

#### Request:

```json
{
    "worker_id" : "5f311667f82c0000b000726f",
    "workergroup_id" : "5f31313d832e00009c002bfe"
}
```
#### Response:

```json
{
    "data": {
        "_id": "5f31313d832e00009c002bfe",
        "name": "Omnis facilis.",
        "updated_at": "2020-08-10T11:36:29.412000Z",
        "created_at": "2020-08-10T11:36:29.412000Z",
        "worker_ids": [
            "5f3116d867080000b6005805",
            "5f311667f82c0000b0007280",
            "5f31291c46510000350011d6",
            "5f312a9924000000f0005d71",
            "5f31291c46510000350011c4",
            "5f311667f82c0000b0007278",
            "5f3116a7005100009f0023b2",
            "5f311667f82c0000b000727c",
            "5f3116d867080000b60057f8",
            "5f311667f82c0000b000726f"
        ],
        "lock_ids": [
            "5f3116a7005100009f002458",
            "5f3116a7005100009f00244a",
            "5f31313d832e00009c002caf",
            "5f31313d832e00009c002ca1",
            "5f3116a7005100009f002442",
            "5f3116a7005100009f002451",
            "5f3116a7005100009f002459",
            "5f3116a7005100009f002450",
            "5f31313d832e00009c002ca4",
            "5f31313d832e00009c002ca5"
        ]
    }
}
```

### III. Delete a worker from a worker group (DELETE):
http://iot-web.test/api/authorize/worker

#### Request:

```json
{
    "worker_id": "5f3116a7005100009f0023a1",
    "workergroup_id": "5f31313d832e00009c002bfd"
}
```

#### Response:

```json
{
    "data": {
        "_id": "5f31313d832e00009c002bfd",
        "name": "Quis doloremque.",
        "updated_at": "2020-08-10T11:36:29.412000Z",
        "created_at": "2020-08-10T11:36:29.412000Z",
        "worker_ids": [
            "5f311667f82c0000b000728a",
            "5f3116d867080000b60057ff",
            "5f311667f82c0000b0007284",
            "5f3116d867080000b60057f0"
        ],
        "lock_ids": [
            "5f3116a7005100009f00244f",
            "5f31313d832e00009c002ca2",
            "5f3116a7005100009f00245a",
            "5f3116a7005100009f002445",
            "5f31313d832e00009c002cb5"
        ]
    }
}
```

### IV. Delete a lock from a worker group (DELETE):
http://iot-web.test/api/authorize/lock

#### Request:

```json
{
    "lock_id": "5f3116a7005100009f002442",
    "workergroup_id": "5f31313d832e00009c002bfd"
}
```

#### Response:

```json
{
    "data": {
        "_id": "5f31313d832e00009c002bfd",
        "name": "Quis doloremque.",
        "updated_at": "2020-08-10T11:36:29.412000Z",
        "created_at": "2020-08-10T11:36:29.412000Z",
        "worker_ids": [
            "5f311667f82c0000b000728a",
            "5f3116d867080000b60057ff",
            "5f311667f82c0000b0007284",
            "5f3116d867080000b60057f0"
        ],
        "lock_ids": [
            "5f3116a7005100009f00244f",
            "5f31313d832e00009c002ca2",
            "5f3116a7005100009f00245a",
            "5f3116a7005100009f002445",
            "5f31313d832e00009c002cb5"
        ]
    }
}
```


### V.  Checks if the Worker has access to the Lock (POST):
 http://iot-web.test/api/access-control

#### Request:

```json
{
    "worker_rfid" : "1641612840195793",
    "device_id" : "5f3116a7005100009f00243f"
}
```

#### Response

```json
{
    "message": "denied",
    "logged": true
}
```

