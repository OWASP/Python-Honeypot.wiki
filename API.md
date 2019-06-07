## API Actions

By using this switch, you will start the API server without any authentication required! to enable the authentication, set api_access_without_key as True in [config.py](https://github.com/zdresearch/OWASP-Honeypot/blob/master/config.py). the authentication key must send as parameter key in every request (could be set as Cookie, GET, POST). after you run the API server, a simple WebUI is also available to use (`index.html`). It shows a few graphs using the API with JQuery and etc...

* All parameters could be sent in GET, POST or Cookie as well.
* `limit` parameter default value is `10`, if you want to set it as unlimited, set it as `0`
* `skip` parameter default value is `0`

### Actions
#### `GET` Count All Events
```json
http://127.0.0.1:5000/api/events/count-all-events
{"count_all_events":416435}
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
[{"_id":{"country":"CN","ip":"58.56.186.54"},"count":89},{"_id":{"country":"SE","ip":"213.89.28.5"},"count":60},{"_id":{"country":"CN","ip":"110.249.212.46"},"count":36},{"_id":{"country":"BR","ip":"187.94.247.23"},"count":24},{"_id":{"country":"CN","ip":"60.191.38.77"},"count":21},{"_id":{"country":"US","ip":"54.193.80.135"},"count":18},{"_id":{"country":"BR","ip":"138.0.227.117"},"count":18},{"_id":{"country":"EG","ip":"156.218.129.21"},"count":15},{"_id":{"country":"US","ip":"209.17.97.18"},"count":15},{"_id":{"country":"BR","ip":"201.43.119.218"},"count":15}]
```

Or you can change the limit (default: 10) and/or skip (default: 0) in ***ALL*** **Array-Based Results** actions.

```json
http://127.0.0.1:5000/api/events/top_ten_ips_in_honeypot_events?limit=1
[{"_id":{"country":"CN","ip":"58.56.186.54"},"count":89}]


http://127.0.0.1:5000/api/events/top_ten_ips_in_honeypot_events?limit=1&skip=1
[{"_id":{"country":"SE","ip":"213.89.28.5"},"count":60}]


http://127.0.0.1:5000/api/events/top_ten_ips_in_honeypot_events?limit=2&skip=5
[{"_id":{"country":"BR","ip":"138.0.227.117"},"count":18},{"_id":{"country":"US","ip":"54.193.80.135"},"count":18}]

```

#### Top Ten IPs Repeated in Honeypot Events By Date
```json
http://127.0.0.1:5000/api/events/top_ten_ips_in_honeypot_events_by_date?date=2018-11-06
[{"_id":{"country":"SE","ip":"213.89.28.5"},"count":60},{"_id":{"country":"BR","ip":"187.94.247.23"},"count":24},{"_id":{"country":"EG","ip":"156.218.129.21"},"count":15},{"_id":{"country":"US","ip":"209.17.97.18"},"count":15},{"_id":{"country":"RU","ip":"37.79.32.139"},"count":6},{"_id":{"country":"EG","ip":"156.203.63.240"},"count":4},{"_id":{"country":"RO","ip":"185.101.107.147"},"count":1}]


http://127.0.0.1:5000/api/events/top_ten_ips_in_honeypot_events_by_date?date=2018-07-19&limit=100
[{"_id":{"country":"SE","ip":"213.89.28.5"},"count":60},{"_id":{"country":"BR","ip":"187.94.247.23"},"count":24},{"_id":{"country":"EG","ip":"156.218.129.21"},"count":15},{"_id":{"country":"US","ip":"209.17.97.18"},"count":15},{"_id":{"country":"RU","ip":"37.79.32.139"},"count":6},{"_id":{"country":"EG","ip":"156.203.63.240"},"count":4},{"_id":{"country":"RO","ip":"185.101.107.147"},"count":1}]
```

#### Top Ten IPs Repeated in Network Events
```json
http://127.0.0.1:5000/api/events/top_ten_ips_in_network_events
[{"_id":{"country":"CN","ip":"58.56.186.54"},"count":295},{"_id":{"country":"FR","ip":"134.119.193.57"},"count":257},{"_id":{"country":"US","ip":"209.141.35.236"},"count":82},{"_id":{"country":"-","ip":"169.254.169.254"},"count":80},{"_id":{"country":"IN","ip":"103.249.205.78"},"count":30},{"_id":{"country":"MX","ip":"148.240.49.191"},"count":26},{"_id":{"country":"GB","ip":"46.101.9.8"},"count":24},{"_id":{"country":"NL","ip":"185.244.25.192"},"count":24},{"_id":{"country":"US","ip":"138.197.214.226"},"count":24},{"_id":{"country":"GB","ip":"206.189.29.229"},"count":21}]

```

#### Top Ten IPs Repeated in Network Events By Date
```json
http://127.0.0.1:5000/api/events/top_ten_ips_in_network_events_by_date?date=2018-07-16
[{"_id":{"country":"FR","ip":"134.119.193.57"},"count":25},{"_id":{"country":"-","ip":"169.254.169.254"},"count":15},{"_id":{"country":"RU","ip":"37.79.32.139"},"count":12},{"_id":{"country":"EG","ip":"156.203.63.240"},"count":8},{"_id":{"country":"US","ip":"209.141.35.236"},"count":7},{"_id":{"country":"CN","ip":"222.186.15.139"},"count":3},{"_id":{"country":"IN","ip":"180.179.158.26"},"count":3},{"_id":{"country":"BR","ip":"177.91.10.239"},"count":3},{"_id":{"country":"TR","ip":"78.189.237.216"},"count":2},{"_id":{"country":"DE","ip":"46.101.199.124"},"count":2}]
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

#### Top Machine Names in Network Events
```json
http://127.0.0.1:5000/api/events/top_network_machine_names
[{"_id":{"machine_name":"stockholm_server_1"},"count":65735}]
```

#### Top Machine Names in Honeypot Events
```json
http://127.0.0.1:5000/api/events/top_honeypot_machine_names
[{"_id":{"machine_name":"stockholm_server_1"},"count":190}]
```

#### Top Network events IPs by Country
```json
http://127.0.0.1:5000/api/events/top_network_ips_by_country?country=DE
[{"_id":{"country":"DE","ip":"129.143.66.13"},"count":27175},{"_id":{"country":"DE","ip":"129.143.66.12"},"count":16964},{"_id":{"country":"DE","ip":"129.143.66.14"},"count":15515},{"_id":{"country":"DE","ip":"31.13.92.52"},"count":6121},{"_id":{"country":"DE","ip":"185.60.216.53"},"count":4123},{"_id":{"country":"DE","ip":"104.111.215.135"},"count":877},{"_id":{"country":"DE","ip":"69.173.144.143"},"count":766},{"_id":{"country":"DE","ip":"52.59.128.192"},"count":638},{"_id":{"country":"DE","ip":"37.252.173.22"},"count":588},{"_id":{"country":"DE","ip":"37.252.173.27"},"count":574}]
```

#### Top Honeypot events IPs by Country
```json
http://127.0.0.1:5000/api/events/top_honeypot_ips_by_country?country=DE
[{"_id":{"country":"DE","ip":"192.168.0.102"},"count":3330}]
```

#### Top Honeypot IPS by Country and by Date
```json
http://127.0.0.1:5000/api/events/top_honeypot_ips_by_country_by_date?country=DE&date=2019-05-18
[{"_id":{"country":"DE","ip":"192.168.0.102"},"count":3123}]
```

#### Top Network events IPs by Country and by Date
```json
http://127.0.0.1:5000/api/events/top_network_ips_by_country_by_date?country=DE&date=2019-05-18
[{"_id":{"country":"DE","ip":"129.143.66.13"},"count":25718},{"_id":{"country":"DE","ip":"129.143.66.12"},"count":15668},{"_id":{"country":"DE","ip":"129.143.66.14"},"count":15515},{"_id":{"country":"DE","ip":"31.13.92.52"},"count":6109},{"_id":{"country":"DE","ip":"185.60.216.53"},"count":4100},{"_id":{"country":"DE","ip":"104.111.215.135"},"count":877},{"_id":{"country":"DE","ip":"69.173.144.143"},"count":766},{"_id":{"country":"DE","ip":"52.59.128.192"},"count":638},{"_id":{"country":"DE","ip":"37.252.173.22"},"count":588},{"_id":{"country":"DE","ip":"37.252.173.27"},"count":574}]
```