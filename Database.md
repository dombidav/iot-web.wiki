![Database UML](https://github.com/dombidav/iot-web/blob/master/doc/Database.png)

```
Table users{
  id int [pk, increment] 
  name varchar
  email varchar
  email_verified_at timestamp
  password varchar
  remember_token varchar
  created_at timestamp
  updated_at timestamp
}

Table devices{
  id int [pk, increment] 
  name varchar
  category varchar
  properties []
  timeout int
  created_at timestamp
  updated_at timestamp
}

Table locks{
  id int [pk, increment] 
  name varchar
  status varchar
  timeout int
  created_at timestamp
  updated_at timestamp
  worker_group_ids Array[varchar]
}
Ref: locks.worker_group_ids > worker_groups.id

Table logs{
  id int [pk, increment] 
  person_id varchar
  subject_id varchar
  description varchar
  modul int
  created_at timestamp
  updated_at timestamp
}

Table worker_groups{
  id int [pk, increment] 
  name varchar
  created_at timestamp
  updated_at timestamp
  worker_ids Array[varchar]
  lock_ids  Array[varchar]
}
Ref: worker_groups.worker_ids > workers.id
Ref: worker_groups.lock_ids > locks.id

Table workers{
  id int [pk, increment] 
  name varchar
  RFID varchar
  created_at timestamp
  updated_at timestamp
  worker_group_ids Array[varchar]
}
Ref: workers.worker_group_ids > worker_groups.id  
```

