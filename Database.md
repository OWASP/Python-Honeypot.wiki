## Database Explained

OWASP Python Honeypot Project currently uses MongoDB to store the data in the server where the OWASP Honeypot is running. That means the server where OWASP Honeypot is running should have MongoDB installed.

Running the honeypot modules would result in the creation of two databases-
- `ohp_events`: for storing event data
- `ohp_file_archive`: for storing network captured files

### OHP Events

The following collections would be created in the database `ohp_events`:
#### Honeypot Events

There is Honeypot events queue which is being maintained for inserting all the honeypot events in the bulk insert as each bulk insert is faster than instantiating insert for each of the records.
The format of the data inserted is:

```python
{
    "_id" : ObjectId("5ed54f5c6beff391fc6ee022"),
    "ip_dest": "140.82.118.4",
    "port_dest": 22,
    "ip_src": "192.168.178.15",
    "port_src": 37638,
    "module_name": "ssh/weak_password",
    "date": "2020-06-01 20:56:27",
    "machine_name": "stockholm_server_1",
    "event_type": "honeypot_event",
    "country_ip_src": "-",
    "country_ip_dest": "US"
}
```

#### Network Events

All the network events data is separated from the honeypot events as they are not harmful to the server running.
Network events can also be used for analysis and hence they are stored in a separate table.
The format of data in the network events collection is:

```python
{
    "_id" : ObjectId("5f2bf8918b7a80b68b617ae9"),
    "ip_dest": "49.12.156.199",
    "port_dest": "443",
    "ip_src": "192.168.178.15",
    "port_src": "59894",
    "protocol": "TCP",
    "machine_name": "stockholm_server_1",
    "date": "2020-08-06 14:33:20",
    "country_ip_src": "-",
    "country_ip_dest": "IN"
}

```

#### Credential Events

There is a special type of event which stores credentials that are obtained from the modules like ssh/strong_password, ftp/strong_password,  http/basic_auth_strong_password and smtp/strong_password.
The format of data in the credential events collection is:

```python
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

These are different type of events which is keeping track of the file path, modified by the hacker on the system as it is very easy to get into the system for weak password modules. Hence the file change events are integrated into modules like ssh/weak_password and ftp/weak_password.
The format of data in file change events collection is:

```python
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

#### Data Events
These are the events used to store data collected from modules like _smtp_ and _ics_.
The format of data in the data events collection is:

```python
{
    "_id" : ObjectId("5f0904cda26d3357a820d564"),
    "ip_dest": "172.18.0.1",
    "module_name": "smtp/mail_honeypot",
    "date": "2020-07-11 00:16:13",
    "data": "helo client.mydomain.com",
    "country": "-",
    "machine_name": "stockholm_server_1"
}
```

### OHP File Archive

The file archive database is used to store the network captured files using the __GridFS__ tool. GridFS is a specification for storing and retrieving large files (exceeding 16 MB). It uses two collections to store a single file:
- `fs.files`: stores file metadata
- `fs.chunks`: stores binary chunks of the file

#### Files collection

The format of the data stored here is:

```python
{
  "_id": ObjectId("5f3453140c86f676b155b473"),
  "filename": "captured-traffic-1597264650.pcap",
  "date": "2020-08-12 22:37:30",
  "splitTimeout": 10,
  "md5": "c3c8dd5dc29f5ddcef552b6d3d8e2ce3",
  "chunkSize": 261120,
  "length": 16384,
  "uploadDate": "2020-08-12T20:37:40.757+00:00"
}
```


#### Chunks collection

The format of the data is:

```python
{
  "_id" : ObjectId("5f33bab2e938f7803705a6c8"),
  "files_id" : ObjectId("5f33bab2e938f7803705a6c7"),
  "n" : 0,
  "data" : Binary('Cg0NCrQAAABNPCsaAQAAAP//////////AgA2AEludGVsKFIpIENvcmUoVE0pIGk3LTk3NTBIIENQVSBAIDIuNjBHSHogKHdpdGgg...', 0)
}
```

## Database Datatypes

In the code, we have defined data-types using classes for storing data specific to each of the databases specified above. The objects of these classes are directly converted to a dictionary and inserted into the database.

These datatypes can be found in the `database/datatypes.py` file.

#### HoneypotEvent Class

```python
class HoneypotEvent(object):
    """
    Object to store Honeypot Event Parameters.
    Attributes:
        ip_dest: Destination IP address (machine)
        port_dest: Destination port (machine)
        ip_src: Source IP address
        port_src: Source port
        date: Date and time of the event
        module_name: Module name ran on the port
        machine_name: Real machine name
        event_type: Type of event
        country_ip_src: Country of source IP Address
        country_ip_dest: Country of destination IP Address
    """

    def __init__(self, ip_dest, port_dest, ip_src,
                 port_src, protocol, module_name, machine_name):
        self.ip_dest = ip_dest
        self.port_dest = port_dest
        self.ip_src = ip_src
        self.port_src = port_src
        self.protocol = protocol
        self.module_name = module_name
        self.machine_name = machine_name
        self.date = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        self.event_type = "honeypot_event"
        self.country_ip_src = None
        self.country_ip_dest = None
```

#### NetworkEvent Class

```python
class NetworkEvent(object):
    """
    Object to store Network Event Parameters
    Attributes:
        ip_dest: Destination IP address (machine)
        port_dest: Destination port (machine)
        ip_src: Source IP address
        port_src: Source port
        date: Date and time of the event
        machine_name: Real machine name
        country_ip_src: Country of source IP Address
        country_ip_dest: Country of destination IP Address
    """

    def __init__(
            self, ip_dest, port_dest,
            ip_src, port_src, protocol, machine_name):
        self.ip_dest = ip_dest
        self.port_dest = port_dest
        self.ip_src = ip_src
        self.port_src = port_src
        self.protocol = protocol
        self.machine_name = machine_name
        self.date = datetime.now().strftime("%Y-%m-%d %H:%M:%S")
        self.country_ip_src = None
        self.country_ip_dest = None
```

#### CredentialEvent Class

```python
class CredentialEvent(object):
    """
    Object to store Credential Event Parameters
    Attributes:
        ip: Client ip used for connecting to the module
        module_name: Which module was accessed
        date: Date and time of the event
        username: Username tried for connecting to modules
        password: Password tried for connecting to modules
        machine_name: Real machine name
        country: Country corresponding to the IP Address
    """

    def __init__(self, ip, module_name, date, username, password):
        self.ip = ip
        self.module_name = module_name
        self.date = date
        self.username = username
        self.password = password
        self.machine_name = None
        self.country = None
```

#### EventData Class

```python
class EventData(object):
    """
    Object to store Honeypot Event Data collected from
    modules such as ICS Module.
    Attributes:
        ip: Client IP used for putting the data
        date: Date and time of the event
        module_name: Module client accessed by the client
        data: Data which is obtained from the client
    """

    def __init__(self, ip, module_name, date, data):
        self.ip = ip
        self.module_name = module_name
        self.date = date
        self.data = data
        self.machine_name = None
        self.country = None
```

#### FileEventsData Class

```python
class FileEventsData(object):
    """
    Object to store file changes events data collected from
    modules such as ftp/ssh weak_password module.
    Attributes:
        file_path: the path of the file which is changed
        status: status of the file would be added/modified/deleted
        module_name: on which module client accessed
        date: datetime of the event
        is_directory: is directory?
    """

    def __init__(self, file_path, status, module_name, date, is_directory):
        self.file_path = file_path
        self.module_name = module_name
        self.date = date
        self.status = status
        self.machine_name = None
        self.is_directory = is_directory
```

#### FileArchive Class

```python
class FileArchive(object):
    """
    Object to store details about captured network traffic files
    to be stored in the File Archive
    """

    def __init__(self, file_path, date, split_timeout):
        self.file_path = file_path
        self.date = date
        self.split_timeout = split_timeout
```


## Inserting to Database

The `database/connector.py` file provides the connector functions required to insert the data into the databases. Inserting to honeypot_event and network events databases take place in 2 steps to reduce I/O operations to the database and improve performance -
1. Adding a record to queue.
2. Pushing all records in the queue to the database.

### Insert to honeypot_event Queue

Add the record to the honeypot event queue.
   - Function Name: `insert_to_honeypot_events_queue`
   - Arguments:
       - honeypot_event: Object of HoneypotEvent class with event parameters
       - honeypot_events_queue: Multiprocessing queue which stores the list of honeypot_events in _dict_ format.
   - Example:

     ```python
     honeypot_event = HoneypotEvent(
            ip_dest="11.22.33.44",
            port_dest=80,
            ip_src="12.23.34.45",
            port_src=1010,
            protocol='TCP',
            module_name="http/basic_auth_weak_password",
            machine_name="stockholm_server_1"
     )
     honeypot_events_queue = Queue()
     # Insert events to queue
     insert_to_honeypot_events_queue(honeypot_event, honeypot_events_queue)
     ```

### Insert to network_event Queue

Add the record to the network event queue.
   - Function Name: `insert_to_network_events_queue`
   - Arguments:
       - network_event: Object of NetworkEvent Class with event parameters
       - network_events_queue: Multiprocessing queue which stores the list of network_events in _dict_ format.
   - Example:

     ```python
     network_event = NetworkEvent(
            ip_dest="13.14.15.16",
            port_dest=8090,
            ip_src="22.33.44.55",
            port_src=1100,
            protocol='UDP',
            machine_name="stockholm_server_1"
     )
     network_events_queue = Queue()
     insert_to_network_events_queue(network_event, network_events_queue)
     ```

### Push event queues to Collections

Insert all the records in both honeypot_events_queue and network_events_queue to the respective collections. The `push_events_to_database_from_thread` function runs in a separate thread, calling this function inside a while loop to ensure regular data push to the collection.
   - Function Name: `push_events_queues_to_database`
   - Arguments:
       - honeypot_events_queue: Multiprocessing queue which stores the list of honeypot_events in _dict_ format.
       - network_events_queue: Multiprocessing queue which stores the list of network_events in _dict_ format.
   - Example:

     ```python
     push_events_queues_to_database(honeypot_events_queue, network_events_queue) 
     ```


### Insert to credential_event Collection

Credential events are directly added to the collection.
   - Function Name: `insert_to_credential_events_collection`
   - Arguments:
       - credential_event: Object of CredentialEvent Class with event parameters
   - Example:

     ```python
     credential_event = CredentialEvent(
            ip="88.99.11.22",
            username="admin",
            password="password",
            module_name="http/basic_auth_weak_password",
            date=datetime.now().strftime("%Y-%m-%d %H:%M:%S")
     )
     insert_to_credential_events_collection(credential_event)
     ```

### Insert to file_change_events Collection

Inserts file change events which are obtained from ftp/ssh weak_password module. It reads the file contents from the file path in the file_change_event_data and adds it to the data to be stored. File change events are directly added to the collection. 
   - Function Name: `insert_to_file_change_events_collection`
   - Arguments:
       - file_change_event_data: Object of FileEventsData Class with event parameters
   - Example:

     ```python
     insert_to_file_change_events_collection(
           FileEventsData(
                file_path=byte_to_str(event.src_path),
                status=byte_to_str(event.event_type),
                module_name=self.module_name,
                date=now(),
                is_directory=event.is_directory
            )
     )
     ```

### Insert to data_events Collection

Insert data collected from module processors of modules such as ICS module and SMTP.

   - Function Name: `insert_to_events_data_collection`
   - Arguments:
       - event_data: Object of EventData Class with ip, module_name, machine_name, date, data
   - Example:

     ```python
     event_data = EventData(
            ip="55.66.77.88",
            module_name="ics/veeder_root_guardian_ast",
            date=datetime.now(),
            data="Test Data"
        )
     insert_to_events_data_collection(event_data)
     ```

### Insert to ohp_file_archive Database

This inserts PCAP files to the file_archive collection using _GridFS_ which splits the file into chunks and stores it.
   - Function Name: `insert_pcap_files_to_collection`
   - Arguments:
       - file_archive: Object of FileArchive Class with file_path, date and split_timeout
   - Example:

     ```python
     insert_pcap_files_to_collection(
          FileArchive(
             output_file_path,
             datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
             3600 # this is in seconds
          )
     )
     ```
     