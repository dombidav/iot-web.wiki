- [Device](#device)
- [Group](#group)
- [Lock](#lock)
- [Log](#log)
- [User](#user)
- [Worker](#worker)

### Device

### Group

- **workers**: defines a many-to-many relationship between the Group and the Worker

- **locks**: defines a many-to-many relationship between the Group and the Lock

### Lock

- **groups**: defines a many-to-many relationship between the Lock and the Group

### Log

- **user**: defines a one-to-one relationship between the Log and the User

- **worker**: defines a one-to-one relationship between the Log and the Worker

- **devices**: defines a many-to-many relationship between the Log and the Device

### User

- **logs**: defines a many-to-many relationship between the User and the Log

### Worker

- **rfid**: returns the worker with the given RFID

- **groups**: defines a many-to-many relationship between the Worker and the Group

- **logs**: defines a many-to-many relationship between the Worker and the Group