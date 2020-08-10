#### I. List all the devices from the database (GET): 
http://iot-web.test/api/devices/fan
 
#### II. Get a device from the database by its Id (GET):
http://iot-web.test/api/device/5f2d4c6e854500001a006080

#### III. Add a new device to the database (POST):
http://iot-web.test/api/device

Body:

{ "name" : "A new device", "category" : "other" }

#### IV. Edit existing device by its Id (PUT):
http://iot-web.test/api/device/5f2d4c6e854500001a006080

Body:

{ "name" : "An updated name", "category" : "fan" }

#### V. Delete the device with the given Id from the database (DELETE):
http://iot-web.test/api/device/5f2d4c6e854500001a006080