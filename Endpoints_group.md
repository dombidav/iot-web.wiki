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
### II. List all the groups with the given parameter(s) (GET):
http://iot-web.test/api/group?name=Reiciendis

#### Response:
```json 
{
    "data": [
        {
            "_id": "5f3b9d2f89350000190005ae",
            "name": "Reiciendis nobis.",
            "updated_at": "2020-08-18T09:19:43.997000Z",
            "created_at": "2020-08-18T09:19:43.997000Z",
            "worker_ids": [
                "5f3b9d2f8935000019000597",
                "5f3b9d2f893500001900059d",
                "5f3b9d2f89350000190005ad",
                "5f3b9d2f893500001900059b",
                "5f3b9d2f89350000190005aa",
                "5f3b9d2f8935000019000598",
                "5f3b9d2f8935000019000592"
            ],
            "lock_ids": [
                "5f3b9d308935000019000665",
                "5f3b9d308935000019000655",
                "5f3b9d308935000019000667",
                "5f3b9d30893500001900065f",
                "5f3b9d308935000019000654",
                "5f3b9d30893500001900066a"
            ]
        },
        {
            "_id": "5f3b9d3089350000190005b7",
            "name": "Reiciendis.",
            "updated_at": "2020-08-18T09:19:44.000000Z",
            "created_at": "2020-08-18T09:19:44.000000Z",
            "worker_ids": [
                "5f3b9d2f893500001900059b",
                "5f3b9d2f893500001900059e",
                "5f3b9d2f89350000190005a5",
                "5f3b9d2f8935000019000598",
                "5f3b9d2f89350000190005a3"
            ],
            "lock_ids": [
                "5f3b9d308935000019000663",
                "5f3b9d308935000019000651",
                "5f3b9d308935000019000662",
                "5f3b9d308935000019000655",
                "5f3b9d30893500001900065c",
                "5f3b9d308935000019000652"
            ]
        }
    ]
}
```

### III. Get a worker group from the database by its Id (GET):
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

### IV. Add a new worker group to the database (POST):
http://iot-web.test/api/group

#### Request:

```json
{
    "name" : "New group xyz"
}
```

#### Response:

```json
{
    "data": {
        "name": "New group xyz",
        "updated_at": "2020-08-10T11:40:53.510000Z",
        "created_at": "2020-08-10T11:40:53.510000Z",
        "_id": "5f313245b652000072000bc2"
    }
}
```

### V. Edit existing worker group by its Id (PUT):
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

### VI. Delete the worker group with the given Id from the database (DELETE):
http://iot-web.test/api/group/5f3132cfb652000072000bc3

