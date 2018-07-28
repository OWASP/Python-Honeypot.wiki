## API Actions

By using this switch, you will start the API server without any authentication required! to enable the authentication, set api_access_without_key as True in [config.py](https://github.com/zdresearch/OWASP-Honeypot/blob/master/config.py). the authentication key must send as parameter key in every request (could be set as Cookie, GET, POST). after you run the API server, a simple WebUI is also available to use (`index.html`). It shows a few graphs using the API with JQuery and etc...

* All parameters could be sent in GET, POST or Cookie as well.
* `limit` parameter default value is `10`, if you want to set it as unlimited, set it as `0`
* `skip` parameter default value is `0`

### Actions
#### count all events
```json
http://127.0.0.1:5000/api/events/count_all_events
{"count_all_events":7039170}
```

#### count all events by date
```json
http://127.0.0.1:5000/api/events/count_all_events_by_date?date=2018-07-16
{"count_all_events_by_date":1633643,"date":["2018-07-16 00:00:00","2018-07-16 23:59:59"]}
```

#### count all honeypot events
```json
http://127.0.0.1:5000/api/events/count_honeypot_events
{"count_honeypot_events":3270311}
```

#### count all honeypot events by date
```json
http://127.0.0.1:5000/api/events/count_honeypot_events_by_date?date=2018-07-16
{"count_honeypot_events_by_date":815897,"date":["2018-07-16 00:00:00","2018-07-16 23:59:59"]}
```

#### count all network events
```json
http://127.0.0.1:5000/api/events/count_network_events
{"count_network_events":3768859}
```

#### count all network events by date
```json
http://127.0.0.1:5000/api/events/count_network_events_by_date?date=2018-07-16
{"count_network_events_by_date":817746,"date":["2018-07-16 00:00:00","2018-07-16 23:59:59"]}
```

### date types
#### Type 1
```json
http://127.0.0.1:5000/api/events/count_network_events_by_date?date=2018-07-16
{"count_network_events_by_date":817746,"date":["2018-07-16 00:00:00","2018-07-16 23:59:59"]}
```
#### Type 2
```json
http://127.0.0.1:5000/api/events/count_network_events_by_date?date=2018-07-16|2018-07-17
{"count_network_events_by_date":1282665,"date":["2018-07-16 00:00:00","2018-07-17 23:59:59"]}
```

#### Type 3
```json
http://127.0.0.1:5000/api/events/count_network_events_by_date?date=2018-07-20 10:00:00
{"count_network_events_by_date":1604503,"date":["2018-07-20 10:00:00","2018-07-20 23:59:59"]}
```

#### Type 4
```json
http://127.0.0.1:5000/api/events/count_network_events_by_date?date=2018-07-20 10:00:00|2018-07-21 12:00:00
{"count_network_events_by_date":1604503,"date":["2018-07-20 10:00:00","2018-07-21 12:00:00"]}
```

#### Top Ten IPs Repeated in Honeypot Events
```json
http://127.0.0.1:5000/api/events/top_ten_ips_in_honeypot_events
[{"_id":"192.168.1.6","count":805},{"_id":"192.168.1.3","count":795},{"_id":"192.168.1.9","count":779},{"_id":"192.168.1.5","count":747},{"_id":"192.168.1.2","count":693},{"_id":"192.168.1.7","count":687},{"_id":"192.168.1.4","count":677},{"_id":"192.168.1.8","count":642},{"_id":"192.168.1.77","count":642},{"_id":"192.168.1.82","count":636}]
```

Or you can change the limit (default: 10) and/or skip (default: 0) in ***ALL*** **Array-Based Results** actions.

```json
http://127.0.0.1:5000/api/events/top_ten_ips_in_honeypot_events?limit=1
[{"_id":"192.168.1.6","count":9918}]

http://127.0.0.1:5000/api/events/top_ten_ips_in_honeypot_events?limit=1&skip=1
[{"_id":"192.168.1.9","count":9908}]

http://127.0.0.1:5000/api/events/top_ten_ips_in_honeypot_events?limit=2&skip=5
[{"_id":"192.168.1.5","count":9869},{"_id":"192.168.1.79","count":9855}]
```

#### Top Ten IPs Repeated in Honeypot Events By Date
```json
http://127.0.0.1:5000/api/events/top_ten_ips_in_honeypot_events_by_date?date=2018-07-19
[{"_id":"192.168.1.103","count":120},{"_id":"192.168.1.168","count":117},{"_id":"192.168.1.72","count":116},{"_id":"192.168.1.160","count":114},{"_id":"192.168.1.166","count":113},{"_id":"192.168.1.57","count":113},{"_id":"192.168.1.170","count":113},{"_id":"192.168.1.105","count":112},{"_id":"192.168.1.107","count":112},{"_id":"192.168.1.131","count":111}]

http://127.0.0.1:5000/api/events/top_ten_ips_in_honeypot_events_by_date?date=2018-07-19&limit=100
[{"_id":"192.168.1.72","count":1109},{"_id":"192.168.1.168","count":1105},{"_id":"192.168.1.252","count":1105},{"_id":"192.168.1.62","count":1097},{"_id":"192.168.1.37","count":1095},{"_id":"192.168.1.160","count":1093},{"_id":"192.168.1.68","count":1092},{"_id":"192.168.1.134","count":1088},{"_id":"192.168.1.198","count":1087},{"_id":"192.168.1.57","count":1081},{"_id":"192.168.1.52","count":1081},{"_id":"192.168.1.177","count":1078},{"_id":"192.168.1.163","count":1078},{"_id":"192.168.1.46","count":1078},{"_id":"192.168.1.213","count":1078},{"_id":"192.168.1.255","count":1078},{"_id":"192.168.1.245","count":1077},{"_id":"192.168.1.90","count":1075},{"_id":"192.168.1.50","count":1075},{"_id":"192.168.1.169","count":1074},{"_id":"192.168.1.1","count":1074},{"_id":"192.168.1.123","count":1074},{"_id":"192.168.1.101","count":1073},{"_id":"192.168.1.67","count":1072},{"_id":"192.168.1.79","count":1072},{"_id":"192.168.1.80","count":1071},{"_id":"192.168.1.40","count":1071},{"_id":"192.168.1.181","count":1069},{"_id":"192.168.1.112","count":1069},{"_id":"192.168.1.133","count":1068},{"_id":"192.168.1.254","count":1067},{"_id":"192.168.1.153","count":1062},{"_id":"192.168.1.25","count":1061},{"_id":"192.168.1.99","count":1060},{"_id":"192.168.1.53","count":1060},{"_id":"192.168.1.145","count":1060},{"_id":"192.168.1.197","count":1060},{"_id":"192.168.1.157","count":1060},{"_id":"192.168.1.43","count":1059},{"_id":"192.168.1.13","count":1059},{"_id":"192.168.1.251","count":1059},{"_id":"192.168.1.194","count":1057},{"_id":"192.168.1.87","count":1057},{"_id":"192.168.1.236","count":1057},{"_id":"192.168.1.146","count":1056},{"_id":"192.168.1.89","count":1055},{"_id":"192.168.1.127","count":1055},{"_id":"192.168.1.105","count":1054},{"_id":"192.168.1.121","count":1053},{"_id":"192.168.1.59","count":1053},{"_id":"192.168.1.173","count":1053},{"_id":"192.168.1.184","count":1052},{"_id":"192.168.1.205","count":1052},{"_id":"192.168.1.202","count":1051},{"_id":"192.168.1.51","count":1051},{"_id":"192.168.1.66","count":1051},{"_id":"192.168.1.185","count":1050},{"_id":"192.168.1.111","count":1050},{"_id":"192.168.1.217","count":1050},{"_id":"192.168.1.93","count":1049},{"_id":"192.168.1.33","count":1049},{"_id":"192.168.1.208","count":1049},{"_id":"192.168.1.9","count":1048},{"_id":"192.168.1.65","count":1048},{"_id":"192.168.1.0","count":1047},{"_id":"192.168.1.183","count":1047},{"_id":"192.168.1.71","count":1047},{"_id":"192.168.1.214","count":1047},{"_id":"192.168.1.171","count":1046},{"_id":"192.168.1.192","count":1046},{"_id":"192.168.1.238","count":1046},{"_id":"192.168.1.211","count":1045},{"_id":"192.168.1.120","count":1045},{"_id":"192.168.1.27","count":1045},{"_id":"192.168.1.229","count":1044},{"_id":"192.168.1.247","count":1044},{"_id":"192.168.1.78","count":1044},{"_id":"192.168.1.223","count":1044},{"_id":"192.168.1.218","count":1043},{"_id":"192.168.1.77","count":1043},{"_id":"192.168.1.114","count":1043},{"_id":"192.168.1.38","count":1043},{"_id":"192.168.1.232","count":1043},{"_id":"192.168.1.150","count":1043},{"_id":"192.168.1.82","count":1042},{"_id":"192.168.1.21","count":1042},{"_id":"192.168.1.242","count":1042},{"_id":"192.168.1.30","count":1042},{"_id":"192.168.1.132","count":1042},{"_id":"192.168.1.178","count":1041},{"_id":"192.168.1.19","count":1041},{"_id":"192.168.1.139","count":1041},{"_id":"192.168.1.86","count":1041},{"_id":"192.168.1.128","count":1040},{"_id":"192.168.1.102","count":1040},{"_id":"192.168.1.81","count":1039},{"_id":"192.168.1.141","count":1039},{"_id":"192.168.1.64","count":1039},{"_id":"192.168.1.239","count":1039},{"_id":"192.168.1.42","count":1039}]
```

#### Top Ten IPs Repeated in Network Events
```json
http://127.0.0.1:5000/api/events/top_ten_ips_in_network_events
[{"_id":"192.168.1.5","count":1423},{"_id":"192.168.1.7","count":1369},{"_id":"192.168.1.4","count":1364},{"_id":"192.168.1.6","count":1313},{"_id":"192.168.1.9","count":1307},{"_id":"192.168.1.3","count":1303},{"_id":"192.168.1.2","count":1284},{"_id":"192.168.1.8","count":1276},{"_id":"192.168.1.66","count":1261},{"_id":"192.168.1.85","count":1242}]
```

#### Top Ten IPs Repeated in Network Events By Date
```json
http://127.0.0.1:5000/api/events/top_ten_ips_in_network_events_by_date?date=2018-07-16
[{"_id":"192.168.1.4","count":286},{"_id":"192.168.1.5","count":284},{"_id":"192.168.1.7","count":260},{"_id":"192.168.1.6","count":217},{"_id":"192.168.1.2","count":210},{"_id":"192.168.1.3","count":208},{"_id":"192.168.1.8","count":198},{"_id":"192.168.1.9","count":177},{"_id":"192.168.1.118","count":78},{"_id":"192.168.1.249","count":77}]
```

#### Top Ten Ports Repeated in Honeypot Events
```json
http://127.0.0.1:5000/api/events/top_ten_ports_in_honeypot_events
[{"_id":80,"count":1140},{"_id":21,"count":71},{"_id":56017,"count":32},{"_id":64712,"count":31},{"_id":43518,"count":31},{"_id":39985,"count":31},{"_id":3518,"count":31},{"_id":1061,"count":31},{"_id":50774,"count":30},{"_id":43363,"count":30}]
```

#### Top Ten Ports Repeated in Honeypot Events By Date
```json
http://127.0.0.1:5000/api/events/top_ten_ports_in_honeypot_events_by_date?date=2018-07-16 
[{"_id":80,"count":1138},{"_id":21,"count":68},{"_id":56017,"count":30},{"_id":64712,"count":29},{"_id":61573,"count":28},{"_id":43518,"count":28},{"_id":21471,"count":28},{"_id":47751,"count":27},{"_id":43363,"count":27},{"_id":35116,"count":27}]
```

#### Top Ten Ports Repeated in Hetwork Events
```json
http://127.0.0.1:5000/api/events/top_ten_ports_in_network_events
[{"_id":80,"count":462},{"_id":443,"count":444},{"_id":22,"count":48},{"_id":45952,"count":35},{"_id":50106,"count":34},{"_id":24622,"count":34},{"_id":61266,"count":33},{"_id":59598,"count":33},{"_id":57242,"count":33},{"_id":50799,"count":33}]
```

#### Top Ten Ports Repeated in Hetwork Events By Date
```json
http://127.0.0.1:5000/api/events/top_ten_ports_in_network_events_by_date?date=2018-07-16
[{"_id":80,"count":459},{"_id":443,"count":441},{"_id":22,"count":42},{"_id":16735,"count":30},{"_id":24157,"count":29},{"_id":35982,"count":28},{"_id":31376,"count":28},{"_id":16355,"count":28},{"_id":60840,"count":27},{"_id":51046,"count":27}]
```

#### Get Honeypot Events
```json
http://127.0.0.1:5000/api/events/get_honeypot_events
[{"country":"-","date":"2018-07-16 17:59:09","ip":"127.0.0.2","module_name":"ftp/weak_password","port":21},{"country":"-","date":"2018-07-16 17:59:09","ip":"127.0.0.2","module_name":"ftp/weak_password","port":21},{"country":"-","date":"2018-07-16 17:59:10","ip":"127.0.0.2","module_name":"ftp/weak_password","port":21}]
```

#### Get Honeypot Events By Date
```json
http://127.0.0.1:5000/api/events/get_honeypot_events_by_date?date=2018-07-22&limit=1&skip=1
[{"country":"-","date":"2018-07-22 01:26:20","ip":"192.168.1.112","module_name":"dummy insert","port":21}]
```

#### Get Network Events
```json
http://127.0.0.1:5000/api/events/get_network_events
[{"country":"-","date":"2018-07-16 17:58:47","ip":"127.0.0.2","port":22},{"country":"-","date":"2018-07-16 17:58:51","ip":"127.0.0.3","port":22},{"country":"-","date":"2018-07-16 17:58:51","ip":"127.0.0.3","port":22},{"country":"-","date":"2018-07-16 17:58:51","ip":"127.0.0.3","port":22},{"country":"-","date":"2018-07-16 17:58:53","ip":"127.0.0.2","port":22}]
```

#### Get Network Events By Date
```json
http://127.0.0.1:5000/api/events/get_network_events_by_date?date=2018-07-21|2018-07-22
[{"country":"-","date":"2018-07-21 23:00:23","ip":"192.168.1.39","port":3389},{"country":"-","date":"2018-07-21 23:00:23","ip":"192.168.1.80","port":3306},{"country":"-","date":"2018-07-21 23:00:23","ip":"192.168.1.217","port":3389},{"country":"-","date":"2018-07-21 23:00:23","ip":"192.168.1.3","port":3389},{"country":"-","date":"2018-07-21 23:00:23","ip":"192.168.1.127","port":3306},{"country":"-","date":"2018-07-21 23:00:23","ip":"192.168.1.39","port":25},{"date":"2018-07-21 23:00:23","ip":"192.168.1.63","port":5900},{"country":"-","date":"2018-07-21 23:00:23","ip":"192.168.1.83","port":3389},{"country":"-","date":"2018-07-21 23:00:23","ip":"192.168.1.157","port":25},{"country":"-","date":"2018-07-21 23:00:23","ip":"192.168.1.76","port":5900}]
```

#### Top Ten Countries in Honeypot Events
```json
http://127.0.0.1:5000/api/events/top_ten_countries_in_honeypot_events
[{"_id":"CN","count":1343},{"_id":"NL","count":664}]
```

#### Top Ten Countries in Honeypot Events By Date
```json
http://127.0.0.1:5000/api/events/top_ten_countries_in_honeypot_events_by_date?date=2018-07-28
[{"_id":"CN","count":143}]
```

#### Top Ten Countries in Network Events
```json
http://127.0.0.1:5000/api/events/top_ten_countries_in_network_events
[{"_id":"CN","count":1443},{"_id":"NL","count":453}]
```

#### Top Ten Countries in Network Events By Date
```json
http://127.0.0.1:5000/api/events/top_ten_countries_in_network_events_by_date?date=2018-07-28
[{"_id":"CN","count":167}]
```
