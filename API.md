## API Actions

By using this switch, you will start the API server without any authentication required! to enable the authentication, set api_access_without_key as True in [config.py](https://github.com/zdresearch/OWASP-Honeypot/blob/master/config.py). the authentication key must send as parameter key in every request (could be set as Cookie, GET, POST). after you run the API server, a simple WebUI is also available to use (`index.html`). It shows a few graphs using the API with JQuery and etc...

* All parameters could be sent in GET call as mentioned in the documentation below.
* `limit` parameter default value is `10`, if you want to set it as unlimited, set it as `0`
* `skip` parameter default value is `0`

### API Endpoints
#### Method: Get events count.
```
  GET /api/events/count/<event_type>
```  
  **URL Params**

| Attribute        | Type           | Required  | Description |
| ---------------- |:---------------:| --------:|  ---------------- |
| event_type      | string | yes | type of event. Valid event types : [honeypot, all, network,credential,file,data ] |
| date      | string      |   no | used for filtering events by date | 

**Success Response:**
  * **Code:** 200 
    **Content:**
```json
{"count":16161952,"date":null}
```
**Error Response:** 
  * **Code:** 404 Not found
    **Content:** 
```json
{"msg":"file/path not found!","status":"error"}
```


#### Method: Get top ten repeated elements in honeypot events
```
  GET /api/events/count/groupby/<event_type>/<element>
```  
  **URL Params**

| Attribute        | Type           | Required  | Description |
| ---------------- |:---------------:| --------:|  ---------------- |
| event_type      | string | yes | type of event. Valid event types : [honeypot, all, network,credential,file,data ]|
| element      | string      |   yes | Used for filtering the events based on the type. Valid element : [ip, country,port,module_name, username, password,machine_name]| 
| date      | string      |   no | used for filtering events by date | 
| country      | string      |   no | used for filtering events by country | 


**Success Response:**
  * **Code:** 200 
    **Content:** 
```json
[{"count":1703,"country":"DE"}]

```
 
**Error Response:** 
  * **Code:** 404 Not found
    **Content:** 
```json
{"msg":"file/path not found!","status":"error"}
```

#### Method: Get events data
```
  GET /api/events/explore/<event_type>
```  

  **URL Params**

| Attribute        | Type           | Required  | Description |
| ---------------- |:---------------:| --------:|  ---------------- |
| event_type      | string | yes | type of event. Valid event types : [honeypot, all, network,credential,file,data ]|
| date      | string      |   no | used for filtering events by date | 
| module_name      | string      |   no | one of the module names supported by the framework. eg: ssh/weak_password | 

**Success Response:**
  * **Code:** 200 
    **Content:** 
```json
[{"count":1703,"country":"DE"}]

```
 
**Error Response:** 
  * **Code:** 404 Not found
    **Content:** 
```json
{"msg":"file/path not found!","status":"error"}
```


#### Method: Get the list of pcap files stored in the file archive

```
  GET /api/pcap/explore
```  

  **URL Params**

| Attribute        | Type           | Required  | Description |
| ---------------- |:---------------:| --------:|  ---------------- |
| date      | string      |   no | used for filtering events by date | 

**Success Response:**
  * **Code:** 200 
    **Content:** 
```json
[]

```


#### Method: Download PCAP files
```
  GET /api/pcap/download
```  

  **URL Params**

| Attribute        | Type           | Required  | Description |
| ---------------- |:---------------:| --------:|  ---------------- |
| _id      | string      |   yes | id of the PCAP file to download | 

**Success Response:**
  * **Code:** 200 
    **Content:** 
```json
[]

```
 
**Error Response:** 
  * **Code:** 404 Not found
    **Content:** 
```json
{"msg":"file/path not found!","status":"error"}
```

#### Method: Get modules list
```
  GET /api/core/list/modules
```  

**Success Response:**
  * **Code:** 200 
    **Content:** 
```json
["ftp/weak_password","ftp/strong_password","ics/veeder_root_guardian_ast","ssh/weak_password","ssh/strong_password","http/basic_auth_strong_password","http/basic_auth_weak_password","smtps/strong_password","smtp/strong_password"]

```



### Actions

#### `GET` Count All Events
```json
http://127.0.0.1:5000/api/events/count/all
{"count":16161952,"date":null}
```


#### `GET` Count All Events By Date
```json
http://127.0.0.1:5000/api/events/count/all?date=2019-05-07
{"count":65925,"date":"2019-05-07"}
```

#### `GET` Count All Honeypot Events
```json
http://127.0.0.1:5000/api/events/count/honeypot
{"count":53505,"date":null}
```

#### `GET` Count All Honeypot Events by Date
```json
http://127.0.0.1:5000/api/events/count/honeypot?date=2019-05-07
{"count":190,"date":"2019-05-07"}
```

#### `GET` Count All Network Events
```json
http://127.0.0.1:5000/api/events/count/network
{"count":16108401,"date":null}
```

#### `GET` Count All Network Events by Date
```json
http://127.0.0.1:5000/api/events/count/network?date=2019-05-07
{"count":65735,"date":"2019-05-07"}
```


### Date Types
#### Type 1
```json
http://127.0.0.1:5000/api/events/count/network?date=2019-05-07
{"count":65735,"date":"2019-05-07"}
```

#### Type 2
```json
http://127.0.0.1:5000/api/events/count/network?date=2019-04-07|2019-05-07
{"count":65735,"date":"2019-04-07|2019-05-07"}
```

#### Type 3
```json
http://127.0.0.1:5000/api/events/count/network?date=2019-04-07 10:00:00
{"count":0,"date":"2019-04-07 10:00:00"}
```

#### Type 4
```json
http://127.0.0.1:5000/api/events/count/network?date=2019-04-07 10:00:00|2019-05-07 12:00:00
{"count":65735,"date":"2019-04-07 10:00:00|2019-05-07 12:00:00"}
```

#### `GET` Top IPs Repeated in Honeypot Events
```json
http://127.0.0.1:5000/api/events/count/groupby/honeypot/ip
[{"count":1691,"ip":"141.58.127.50"},{"count":12,"ip":"129.143.66.147"}]

http://127.0.0.1:5000/api/events/count/groupby/honeypot/ip?date=2019-05-07
[{"count":12,"ip":"129.143.66.147"}]

http://127.0.0.1:5000/api/events/count/groupby/honeypot/ip?date=2019-05-07&country=DE
[{"count":190,"ip":"129.143.66.147"}]

http://127.0.0.1:5000/api/events/count/groupby/honeypot/ip?country=DE
[{"count":1691,"ip":"141.58.127.50"},{"count":12,"ip":"129.143.66.147"}]
```



Or you can change the limit (default: 10) and/or skip (default: 0) in ***ALL*** **Array-Based Results** actions.

```json
http://127.0.0.1:5000/api/events/network-events-ips?limit=1
[{"_id":{"country_ip_dest":"DE","ip_dest":"192.168.0.102"},"count":251050}]


http://127.0.0.1:5000/api/events/network-events-ips?limit=1&skip=1
[{"_id":{"country_ip_dest":"DE","ip_dest":"129.143.66.13"},"count":27175}]

http://127.0.0.1:5000/api/events/network-events-ips?limit=2&skip=5
[{"_id":{"country_ip_dest":"DE","ip_dest":"31.13.92.52"},"count":6121},{"_id":{"country_ip_dest":"DE","ip_dest":"185.60.216.53"},"count":4123}]

```

#### `GET` Top Ports Repeated in Honeypot Events
```json
http://127.0.0.1:5000/api/events/honeypot-events-ports
[{"_id":{"country_ip_dest":"DE","port":80},"count":3300},{"_id":{"country_ip_dest":"DE","port":22},"count":30}]

http://127.0.0.1:5000/api/events/honeypot-events-ports?date=2019-05-07
[{"_id":{"country_ip_dest":"DE","port":80},"count":190}]

http://127.0.0.1:5000/api/events/honeypot-events-ports?date=2019-05-07&country_ip_dest=DE
[{"_id":{"country_ip_dest":"DE","port":80},"count":190}]

http://127.0.0.1:5000/api/events/honeypot-events-ports?country_ip_dest=DE
[{"_id":{"country_ip_dest":"DE","port":80},"count":3300},{"_id":{"country_ip_dest":"DE","port":22},"count":30}]

```

#### `GET` Top Ports Repeated in Network Events
```json
http://127.0.0.1:5000/api/events/network-events-ports
[{"_id":{"country_ip_dest":"-","port":443},"count":250720},{"_id":{"country_ip_dest":"US","port":52692},"count":13871},{"_id":{"country_ip_dest":"DE","port":45142},"count":9941},{"_id":{"country_ip_dest":"DE","port":51092},"count":5930},{"_id":{"country_ip_dest":"DE","port":50898},"count":4801},{"_id":{"country_ip_dest":"DE","port":51012},"count":4635},{"_id":{"country_ip_dest":"DE","port":52034},"count":4002},{"_id":{"country_ip_dest":"DE","port":32898},"count":3632},{"_id":{"country_ip_dest":"DE","port":36110},"count":3503},{"_id":{"country_ip_dest":"DE","port":50718},"count":3341}]

http://127.0.0.1:5000/api/events/network-events-ports?date=2019-05-07
[{"_id":{"country_ip_dest":"-","port":443},"count":42318},{"_id":{"country_ip_dest":"US","port":52692},"count":13871},{"_id":{"country_ip_dest":"US","port":33662},"count":1274},{"_id":{"country_ip_dest":"DE","port":58576},"count":1208},{"_id":{"country_ip_dest":"US","port":57896},"count":887},{"_id":{"country_ip_dest":"US","port":33700},"count":728},{"_id":{"country_ip_dest":"US","port":33702},"count":677},{"_id":{"country_ip_dest":"US","port":59398},"count":555},{"_id":{"country_ip_dest":"DE","port":58556},"count":352},{"_id":{"country_ip_dest":"DE","port":58554},"count":285}]

http://127.0.0.1:5000/api/events/network-events-ports?date=2019-05-07&country_ip_dest=US
[{"_id":{"country_ip_dest":"US","port":52692},"count":13871},{"_id":{"country_ip_dest":"US","port":33662},"count":1274},{"_id":{"country_ip_dest":"US","port":57896},"count":887},{"_id":{"country_ip_dest":"US","port":33700},"count":728},{"_id":{"country_ip_dest":"US","port":33702},"count":677},{"_id":{"country_ip_dest":"US","port":59398},"count":555},{"_id":{"country_ip_dest":"US","port":37152},"count":242},{"_id":{"country_ip_dest":"US","port":50882},"count":204},{"_id":{"country_ip_dest":"US","port":59442},"count":139},{"_id":{"country_ip_dest":"US","port":44738},"count":101}]

http://127.0.0.1:5000/api/events/network-events-ports?country_ip_dest=US
[{"_id":{"country_ip_dest":"US","port":52692},"count":13871},{"_id":{"country_ip_dest":"US","port":41636},"count":3188},{"_id":{"country_ip_dest":"US","port":38320},"count":1924},{"_id":{"country_ip_dest":"US","port":33662},"count":1274},{"_id":{"country_ip_dest":"US","port":33308},"count":1060},{"_id":{"country_ip_dest":"US","port":45792},"count":1004},{"_id":{"country_ip_dest":"US","port":57896},"count":887},{"_id":{"country_ip_dest":"US","port":46668},"count":873},{"_id":{"country_ip_dest":"US","port":40872},"count":813},{"_id":{"country_ip_dest":"US","port":52204},"count":808}]

```

#### `GET` Honeypot Events
```json
http://127.0.0.1:5000/api/events/honeypot-events
[{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:13","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80}]

http://127.0.0.1:5000/api/events/honeypot-events?date=2019-05-07
[{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:12","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80},{"country_ip_dest":"DE","date":"2019-05-07 11:51:13","ip_dest":"192.168.0.102","machine_name":"stockholm_server_1","module_name":"http/basic_auth_weak_password","port":80}]
```

