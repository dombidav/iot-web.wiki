### I. List all the worker groups from the database (GET): 
http://iot-web.test/api/group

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
http://iot-web.test/api/group/5f31313d832e00009c002bfe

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

### III. Add a new worker group to the database (POST):
http://iot-web.test/api/group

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
http://iot-web.test/api/group/5f3132cfb652000072000bc3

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
```

### V. Delete the worker group with the given Id from the database (DELETE):
http://iot-web.test/api/group/5f3132cfb652000072000bc3

### VI. Add a lock to a worker group (POST):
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

### VII. Add a worker to a worker group (POST):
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