### I. List all the worker groups from the database (GET): 
http://iot-web.test/api/workergroup

#### Response:

 
### II. Get a worker group from the database by its Id (GET):
http://iot-web.test/api/workergroup/5f2d1a127f1b0000880023de

### III. Add a new worker group to the database (POST):
http://iot-web.test/api/workergroup

#### Request:

```json
{
    "name" : "New group"
}
```

### IV. Edit existing worker group by its Id (PUT):
http://iot-web.test/api/workergroup/5f2d1a127f1b0000880023dc

#### Request:

```json
{
    "name" : "Updated name"
}
```

### V. Delete the worker group with the given Id from the database (DELETE):
http://iot-web.test/api/workergroup/5f2d1a127f1b0000880023dc

### VI. Add a lock to a worker group (POST):
http://iot-web.test/api/authorize/lock

#### Request:
```json
{
    "lock_id" : "5f2d4c6e854500001a00615c",
    "workergroup_id" : "5f2d4c6e854500001a0060bd"
}
```

### VII. Add a worker to a worker group (POST):
http://iot-web.test/api/authorize/worker

#### Request:

```json
{
    "worker_id" : "5f2d4c6e854500001a00609e",
    "workergroup_id" : "5f2d4c6e854500001a0060bd"
}
```