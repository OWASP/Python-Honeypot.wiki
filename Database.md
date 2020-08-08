### Database Explained

OWASP Python Honeypot Project currently uses MongoDB to store the data in the server where the OWASP Honeypot is running. That means the server where OWASP Honeypot is running should have MongoDB installed.

There are 3 tables which would be created in the database.
#### Honeypot Events

There is Honeypot events  queue which is being maintained for inserting all the honeypot events in bulk insert as each bulk insert is faster than instantiating insert for each of the records.
The format of the data inserted is 
```
{
    "_id" : ObjectId("5d095f03ccda7442f6be6af7"),
    "ip" : "192.168.0.102",
    "port" : 80,
    "module_name" : "http/basic_auth_weak_password",
    "date" : "2019-06-19 00:00:35",
    "machine_name" : "stockholm_server_1",
    "country" : "DE",
    "event_type" : "honeypot_event"
}
```

#### Network Events

All the network events data is separated from the honeypot events as they are not harmful for the server running.
Network events can also be use for analysis and hence they are stored in a separate table.
The format for network events is
```
{
    "_id" : ObjectId("5cd155104b23fe10ea88f97e"),
    "ip" : "54.192.202.206",
    "port" : 38548,
    "date" : "2019-05-07 11:51:12",
    "machine_name" : "stockholm_server_1",
    "country" : "DE"
}

```

#### Credential Events

These are special type of events which are storing credentials which are obtained from the modules like ssh/strong_password ,ftp/strong_password and http/basic_auth_strong_password. 
The format for credential events is 
```
{
    "_id" : ObjectId("5d504507cb1355b3e3ed7e28"),
    "ip" : "172.18.0.1",
    "module_name" : "1",
    "date" : "22",
    "username" : "http/basic_auth_strong_password",
    "password" : "2019-07-24 09:37:40",
    "country" : "DE",
    "machine_name" : "stockholm_server_1"
}
```

#### File Change Events

These are special type of events which is keeping track of the file path, modified by the hacker on the system as it is very easy to get into the system for weak password modules. Hence the file change events is integrated in modules like ssh/weak_password and ftp/weak_password.
The format for file change events is
```
{
    "_id" : ObjectId("5f18c1c3803c26c76f3c11bd"),
    "file_path" : "/root/OWASP-Honeypot/tmp/ohp_ssh_weak_container/.bash_history",
    "module_name" : "ssh/weak_password",
    "date" : "2020-07-23 00:46:27",
    "status" : "modified",
    "machine_name" : "stockholm_server_1",
    "is_directory" : False
}
```