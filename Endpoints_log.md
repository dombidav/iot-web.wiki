### I. List all the logs from the database (GET): 
http://iot-web.test/api/log

#### Response:

```json
 "data": [
        {
            "_id": "5f2d4c6e854500001a0060da",
            "person_id": "5f2d4c6e854500001a0060b2",
            "subject_id": "5f2d4c6e854500001a006082",
            "description": "Ut aut possimus et aut officia. Unde molestias vel natus quaerat error corporis.",
            "model": 4,
            "updated_at": "2020-08-07T12:43:26.534000Z",
            "created_at": "2020-08-07T12:43:26.534000Z"
        },
    { }
  ]
}
```
### II. List all the logs with the given parameter(s) (GET):
http://iot-web.test/api/log?model=9

#### Response:
```json
{
    "data": [
        {
            "_id": "5f3b9d3089350000190005cc",
            "person_id": "5f3b9d2f89350000190005ab",
            "subject_id": "5f3b9d2f8935000019000583",
            "description": "Assumenda enim nemo ea laudantium sit. Beatae earum non quasi debitis.",
            "model": 9,
            "updated_at": "2020-08-18T09:19:44.139000Z",
            "created_at": "2020-08-18T09:19:44.139000Z"
        },
        {
            "_id": "5f3b9d3089350000190005d0",
            "person_id": "5f3b9d2f89350000190005ad",
            "subject_id": "5f3b9d2f893500001900057c",
            "description": "Fuga odit voluptas porro non perferendis in et ipsam. Ut molestias ut deleniti error.",
            "model": 9,
            "updated_at": "2020-08-18T09:19:44.140000Z",
            "created_at": "2020-08-18T09:19:44.140000Z"
        },
        {
            "_id": "5f3b9d3089350000190005d3",
            "person_id": "5f3b9d2f893500001900059c",
            "subject_id": "5f3b9d2f8935000019000574",
            "description": "Explicabo qui vitae molestiae voluptas repudiandae autem. Consequuntur rerum dolorum ad.",
            "model": 9,
            "updated_at": "2020-08-18T09:19:44.141000Z",
            "created_at": "2020-08-18T09:19:44.141000Z"
        },
        {
            "_id": "5f3b9d3089350000190005d6",
            "person_id": "5f3b9d2f8935000019000596",
            "subject_id": "5f3b9d2f8935000019000588",
            "description": "Distinctio facilis doloribus vel nostrum ab quae. Veritatis aut rerum et voluptatem omnis quo dolore qui.",
            "model": 9,
            "updated_at": "2020-08-18T09:19:44.142000Z",
            "created_at": "2020-08-18T09:19:44.142000Z"
        },
        {
            "_id": "5f3b9d3089350000190005e7",
            "person_id": "5f3b9d2f8935000019000592",
            "subject_id": "5f3b9d2f893500001900058b",
            "description": "Eaque quod totam nisi necessitatibus itaque. Repellat et enim alias dignissimos animi enim quae et.",
            "model": 9,
            "updated_at": "2020-08-18T09:19:44.146000Z",
            "created_at": "2020-08-18T09:19:44.146000Z"
        },
        {
            "_id": "5f3b9d3089350000190005eb",
            "person_id": "5f3b9d2f89350000190005a0",
            "subject_id": "5f3b9d2f8935000019000589",
            "description": "Libero in omnis qui cum. Nobis dolor est est nobis pariatur nihil.",
            "model": 9,
            "updated_at": "2020-08-18T09:19:44.147000Z",
            "created_at": "2020-08-18T09:19:44.147000Z"
        },
        {
            "_id": "5f3b9d308935000019000604",
            "person_id": "5f3b9d2f8935000019000596",
            "subject_id": "5f3b9d2f8935000019000581",
            "description": "Iusto dolor repudiandae commodi ea aliquam.",
            "model": 9,
            "updated_at": "2020-08-18T09:19:44.155000Z",
            "created_at": "2020-08-18T09:19:44.155000Z"
        },
        {
            "_id": "5f3b9d308935000019000609",
            "person_id": "5f3b9d2f89350000190005a7",
            "subject_id": "5f3b9d2f893500001900058e",
            "description": "Aut repellendus molestiae autem magni. Quia ipsum consequatur nesciunt adipisci omnis enim ipsa.",
            "model": 9,
            "updated_at": "2020-08-18T09:19:44.156000Z",
            "created_at": "2020-08-18T09:19:44.156000Z"
        },
        {
            "_id": "5f3b9d30893500001900060d",
            "person_id": "5f3b9d2f8935000019000599",
            "subject_id": "5f3b9d2f8935000019000578",
            "description": "Nam dolores nisi sequi voluptates qui quo. Vel cupiditate impedit dolorem qui.",
            "model": 9,
            "updated_at": "2020-08-18T09:19:44.157000Z",
            "created_at": "2020-08-18T09:19:44.157000Z"
        },
        {
            "_id": "5f3b9d308935000019000630",
            "person_id": "5f3b9d2f89350000190005a4",
            "subject_id": "5f3b9d2f8935000019000589",
            "description": "Debitis aut odit excepturi tempora dolor harum doloremque. Quidem laborum dolores doloremque quod quisquam et.",
            "model": 9,
            "updated_at": "2020-08-18T09:19:44.167000Z",
            "created_at": "2020-08-18T09:19:44.167000Z"
        },
        {
            "_id": "5f3b9d308935000019000643",
            "person_id": "5f3b9d2f8935000019000590",
            "subject_id": "5f3b9d2f8935000019000585",
            "description": "Voluptatem praesentium debitis culpa iste et non quidem molestiae.",
            "model": 9,
            "updated_at": "2020-08-18T09:19:44.172000Z",
            "created_at": "2020-08-18T09:19:44.172000Z"
        },
        {
            "_id": "5f3b9d308935000019000645",
            "person_id": "5f3b9d2f89350000190005a8",
            "subject_id": "5f3b9d2f8935000019000575",
            "description": "Possimus sunt voluptatem sit mollitia sapiente quis. Minima nam rerum sequi eos amet unde debitis.",
            "model": 9,
            "updated_at": "2020-08-18T09:19:44.173000Z",
            "created_at": "2020-08-18T09:19:44.173000Z"
        },
        {
            "_id": "5f3b9d30893500001900064a",
            "person_id": "5f3b9d2f89350000190005a7",
            "subject_id": "5f3b9d2f893500001900057f",
            "description": "Rem dolore et et et ut sint velit necessitatibus.",
            "model": 9,
            "updated_at": "2020-08-18T09:19:44.174000Z",
            "created_at": "2020-08-18T09:19:44.174000Z"
        }
    ]
}
```

### III. Get a log from the database by its Id (GET):
http://iot-web.test/api/log/5f3116a7005100009f0023c9

#### Response:

```json
{
    "data": {
        "_id": "5f3116a7005100009f0023c9",
        "person_id": "5f311667f82c0000b000727a",
        "subject_id": "5f3116a7005100009f002383",
        "description": "Sint distinctio mollitia molestias et reiciendis.",
        "model": 7,
        "updated_at": "2020-08-10T09:43:03.353000Z",
        "created_at": "2020-08-10T09:43:03.353000Z"
    }
}
```

### IV. Add a new log to the database (POST):
http://iot-web.test/api/log

#### Request:

```json
{
   "person_id": "5f2d1a127f1b0000880023c0",
   "subject_id" : "5f2d1a127f1b0000880023a5",
   "description" : "This is a description",
   "model": "8"
}
```

#### Response:

```json
{
    "data": {
        "person_id": "5f2d1a127f1b0000880023c0",
        "subject_id": "5f2d1a127f1b0000880023a5",
        "description": "This is a description",
        "model": "8",
        "updated_at": "2020-08-10T09:28:05.656000Z",
        "created_at": "2020-08-10T09:28:05.656000Z",
        "_id": "5f311325301c0000270018d6"
    }
}
```


### V. Edit existing log by its Id (PUT):
http://iot-web.test/api/log/5f3116a7005100009f0023ca

#### Request:

```json
{
    "person_id": "5f2d1a127f1b000000000000",
    "subject_id" : "5f2d1a127f1b000000000000",
    "description" : "This is an updated description",
    "model": "1"
}
```

#### Response:

```json
{
    "data": {
        "_id": "5f3116a7005100009f0023ca",
        "person_id": "5f2d1a127f1b000000000000",
        "subject_id": "5f2d1a127f1b000000000000",
        "description": "This is an updated description",
        "model": "1",
        "updated_at": "2020-08-10T09:28:39.048000Z",
        "created_at": "2020-08-10T09:28:05.656000Z"
    }
}
```


### VI. Delete the log with the given Id from the database (DELETE):
http://iot-web.test/api/log/5f311325301c0000270018d6

#### Response:

"Log deleted"