#### I. List all the locks from the database (GET): 
http://iot-web.test/api/lock

#### II. Get a lock from the database by its Id (GET):
http://iot-web.test/api/lock/5f2d1a127f1b00008800247c

#### III. Add a new lock to the database (POST):
http://iot-web.test/api/lock

Body:

{ "name" : "A new lock" }

#### IV. Edit existing lock by its Id (PUT):
http://iot-web.test/api/lock/5f2d1a127f1b00008800247c

Body:

{ "name": "Updated name" }

#### V. Delete the lock with the given Id from the database (DELETE):
http://iot-web.test/api/lock/5f2d4092a2550000fd006314