- [DeviceController](#deviceController)
- [GroupController](#groupController)
- [WorkerController](#workerController)
- [LockController](#lockController)
- [LogController](#logController)
- [WorkerAccessController](#workerAccessController)

### DeviceController

- **CRUD** operations: index, show, update, delete

- **keepAlive**: sets updated_at field to now, if the Device exists

### GroupController

- **CRUD** operations: index, show, update, delete

- **addWorker**: add a Worker to a Group by their Ids

- **deleteWorker**: delete a Worker with the given Id from a Group with the given Id

- **addLock**: add a Lock to a Group by their Ids

- **deleteWorker**: delete a Lock with the given Id from a Group with the given Id


### WorkerController

- **CRUD** operations: index, show, update, delete

### LockController

- **CRUD** operations: index, show, update, delete

- **keepAlive**: sets updated_at field to now, if the Lock exists

### LogController

- **CRUD** operations: index, show, update, delete

### WorkerAccessController
- **access**: checks if the Worker (by it's RFID) has access to the lock with the given Id

- **getStatus**: returns the Lock's status

- **setStatus**: sets the Lock's status

- **getLogging**: returns the Logging status

- **setLogging**: sets the Logging status
