#### I. List all the workers from the database (GET): 
 http://iot-web.test/api/worker
 
#### II. Get a worker from the database by its Id (GET):
http://iot-web.test/api/worker/5f2d1a127f1b0000880023be

#### III. Add a new worker to the database (POST):
http://iot-web.test/api/worker

Body:

{ "name" : "Xy", "rfid" : "0000000000000000" }

#### IV. Edit existing worker by its Id (PUT):
http://iot-web.test/api/worker/5f2d3f09a2550000fd006313

Body:

{ "name" : "Updated name" }

#### V. Delete the worker with the given Id from the database (DELETE):
http://iot-web.test/api/worker/5f2d3f09a2550000fd006313