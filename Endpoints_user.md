### I. List all the users from the database (GET):
http://iot-web.test/api/user

#### Response:
```json
{
    "status": "success",
    "users": [
        {
            "_id": "5f439e2e15720000f5001cda",
            "name": "Supervisor1",
            "email": "supervisor1@iot-web.test",
            "email_verified_at": "2020-08-24T11:02:06.210000Z",
            "api-key": "6e3f9b-fd0dd7-3328a3-e51762-93a0d6-81951",
            "role": 2,
            "updated_at": "2020-08-24T11:02:06.216000Z",
            "created_at": "2020-08-24T11:02:06.216000Z"
        },
        {
            "_id": "5f439e2e15720000f5001cdb",
            "name": "Supervisor2",
            "email": "supervisor2@iot-web.test",
            "email_verified_at": "2020-08-24T11:02:06.219000Z",
            "api-key": "0e3d8e-2a80bd-caffd4-e45876-1c2b1a-24947",
            "role": 2,
            "updated_at": "2020-08-24T11:02:06.219000Z",
            "created_at": "2020-08-24T11:02:06.219000Z"
        },
       { }
   ]
}
```

### II. Get a user from the database by its Id (GET):
http://iot-web.test/api/user/5f439e2e15720000f5001cf0

#### Response:
```json 
{
    "status": "success",
    "user": {
        "_id": "5f439e2e15720000f5001cf0",
        "name": "Dr. Rosa Mitchell IV",
        "email": "okozey@example.net",
        "email_verified_at": "2020-08-24T11:02:06.221000Z",
        "api-key": "e9ce71-40eb56-0d6d1d-ad803b-912277-70658",
        "role": 2,
        "updated_at": "2020-08-24T11:02:06.231000Z",
        "created_at": "2020-08-24T11:02:06.231000Z"
    }
}
```

### III. Add a new user to the database (POST):
http://iot-web.test/api/user

#### Request:
```json
{
    "name": "XYZ user",
    "email": "1234@gmail.com",
    "password" : "xyzNew1234"
    
}
```

#### Response:
```json
{
    "data": {
        "name": "XYZ user",
        "email": "1234@gmail.com",
        "ApiKey": "35ec68-907745-b0ada9-e69f21-857580-82373",
        "role": 2,
        "updated_at": "2020-08-28T13:32:37.182000Z",
        "created_at": "2020-08-28T13:32:37.182000Z",
        "_id": "5f490775bf790000fc00706b"
    }
}
```

### IV. Edit existing user by its Id (PUT):
http://iot-web.test/api/user/5f439e2e15720000f5001cdc

#### Request:
```json
{
    "name":"updated name",
    "password": "update"

}
```

#### Response:
```json
{
    "data": {
        "_id": "5f439e2e15720000f5001cdc",
        "name": "updated name",
        "email": "dconn@example.com",
        "email_verified_at": "2020-08-24T11:02:06.220000Z",
        "api-key": "b5633d-56a1b8-f2aaf7-4a977f-0f26b9-11923",
        "role": 2,
        "updated_at": "2020-08-24T14:17:29.861000Z",
        "created_at": "2020-08-24T11:02:06.223000Z"
    }
}
```

### V. Delete the user with the given Id from the database (DELETE):
http://iot-web.test/api/user/5f439e2e15720000f5001ce0

#### Response:
```json
{
    "data": {
        "_id": "5f439e2e15720000f5001ce0",
        "name": "Prof. Willy Borer",
        "email": "brandon.kunze@example.org",
        "email_verified_at": "2020-08-24T11:02:06.220000Z",
        "api-key": "757d4f-7964f1-39ae3b-cfd6b9-56cc8f-12068",
        "role": 2,
        "updated_at": "2020-08-24T11:02:06.224000Z",
        "created_at": "2020-08-24T11:02:06.224000Z"
    }
}
```


       
        