#### I. List all the logs from the database (GET): 
http://iot-web.test/api/log
 
#### II. Get a log from the database by its Id (GET):
http://iot-web.test/api/log/5f2d1a127f1b0000880023fa

#### III. Add a new log to the database (POST):
http://iot-web.test/api/log

Body:

{
   "person_id": "5f2d1a127f1b0000880023c0",
   "subject_id" : "5f2d1a127f1b0000880023a5",
   "description" : "This is a description",
   "model": "8"
}

#### IV. Edit existing log by its Id (PUT):
http://iot-web.test/api/log/5f2d1a127f1b0000880023fa

Body:

{
    "person_id": "5f2d1a127f1b000000000000",
    "subject_id" : "5f2d1a127f1b000000000000",
    "description" : "This is an updated description",
    "model": "1"
}


#### V. Delete the log with the given Id from the database (DELETE):
http://iot-web.test/api/log/5f2d1a127f1b0000880023fa