```

      ______          __      _____ _____
     / __ \ \        / /\    / ____|  __ \
    | |  | \ \  /\  / /  \  | (___ | |__) |
    | |  | |\ \/  \/ / /\ \  \___ \|  ___/
    | |__| | \  /\  / ____ \ ____) | |
     \____/   \/  \/_/    \_\_____/|_|
                      _    _                        _____      _
                     | |  | |                      |  __ \    | |
                     | |__| | ___  _ __   ___ _   _| |__) |__ | |_
                     |  __  |/ _ \| "_ \ / _ \ | | |  ___/ _ \| __|
                     | |  | | (_) | | | |  __/ |_| | |  | (_) | |_
                     |_|  |_|\___/|_| |_|\___|\__, |_|   \___/ \__|
                                               __/ |
                                              |___/

usage: OWASP Honeypot [-m SELECTED_MODULES] [-x EXCLUDED_MODULES]
                 [-s VIRTUAL_MACHINE_STORAGE_LIMIT]
                 [-r VIRTUAL_MACHINE_CONTAINER_RESET_FACTORY_TIME_SECONDS]
                 [--start-api-server] [--verbose] [--disable-colors] [-h]

OHP Engine:
  OHP Engine input options

  -m SELECTED_MODULES, --select-module SELECTED_MODULES
                        select module(s) ['ftp/weak_password',
                        'http/basic_auth_weak_password', 'ssh/weak_password']
  -x EXCLUDED_MODULES, --exclude-module EXCLUDED_MODULES
                        select modules(s) to exclude ['ftp/weak_password',
                        'http/basic_auth_weak_password', 'ssh/weak_password']
  -s VIRTUAL_MACHINE_STORAGE_LIMIT, --vm-storage-limit VIRTUAL_MACHINE_STORAGE_LIMIT
                        virtual machine storage limit
  -r VIRTUAL_MACHINE_CONTAINER_RESET_FACTORY_TIME_SECONDS, --vm-reset-factory-time VIRTUAL_MACHINE_CONTAINER_RESET_FACTORY_TIME_SECONDS
                        virtual machine reset factory time
  --start-api-server    start API server
  --verbose             enable verbose mode
  --disable-colors      disable colors in CLI
  -h, --help            print this help menu

```

if you execute`python ohp.py` it will be run by default configuration, otherwise, it will follow your commands. 
### `m`, `--select-module`
simply you may select module by using `-m` switch (e.g. `-m ftp/weak_password` or `-m ftp/weak_password,ssh/weak_password` (to select multi-modules)). 

### `-x`, `--exclude-module`
if you are using default config (e.g. `"default_selected_modules": "ftp/weak_password,ssh/weak_password,http/basic_auth_weak_password") and you would like to exclude any module at the moment, you can use `-x` switch (multiple module could be selected by `,` as well). 

### `-s`, `--vm-storage-limit`
this switch is not working at the moment, to limit the container storage modify`/etc/init.d/docker`.

```bash
log_begin_msg "Starting $DOCKER_DESC: $BASE"
start-stop-daemon --start --background \
	--no-close \
	--exec "$DOCKERD" \
	--pidfile "$DOCKER_SSD_PIDFILE" \
	--make-pidfile \
	-- \
		-p "$DOCKER_PIDFILE" \
		$DOCKER_OPTS \
			>> "$DOCKER_LOGFILE" 2>&1
log_end_msg $?
```

* change to (add `--storage-opt dm.basesize=0.5G`)

```bash
log_begin_msg "Starting $DOCKER_DESC: $BASE"
start-stop-daemon --start --background \
	--no-close \
	--exec "$DOCKERD" --storage-opt dm.basesize=0.5G \
	--pidfile "$DOCKER_SSD_PIDFILE" \
	--make-pidfile \
	-- \
		-p "$DOCKER_PIDFILE" \
		$DOCKER_OPTS \
			>> "$DOCKER_LOGFILE" 2>&1
log_end_msg $?
```

### `-r`, `--vm-reset-factory-time` to prevent being a zombie or botnet, you can reset the container every period of time by using this switch. the input is seconds. so if you want to reset every one hour its `-r 3600`

### `--start-api-server`
by using this switch, you will start the API server without any authentication required! to enable the authentication, set `api_access_without_key` as `True` in [config.py](https://github.com/zdresearch/OWASP-Honeypot/blob/master/config.py). the authentication key must send as parameter `key` in every request (could be set as Cookie, GET, POST).

### `--verbose`
To see more information while running the OWASP Honeypot

### `--disable-colors`
To disable the colors in printing use this switch!

### `-h`, `--help`
You know about this!

![image_2018-07-17_01-48-26](https://user-images.githubusercontent.com/7676267/42784742-63f95a2e-8965-11e8-8d64-435f6182dcf2.png)

## Configuration File

#### Framework Configuration`config.py`
it contains framework default configs.

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-

import random
import socket

from core._time import hours


def api_configuration():
    """
    API Config (could be modify by user)

    Returns:
        a JSON with API configuration
    """
    return {  # OWASP Honeypot API Default Configuration
        "api_host": "127.0.0.1",
        "api_port": 5000,
        "api_debug_mode": False,
        "api_access_without_key": True,
        "api_access_key": "".join(random.choice("0123456789abcdef") for _ in range(32)),
        "api_client_white_list": {
            "enabled": False,
            "ips": ["127.0.0.1", "10.0.0.1", "192.168.1.1"]
        },
        "api_access_log": {
            "enabled": False,
            "filename": "ohp_api_access.log"
        },
        "api_database": "mongodb://127.0.0.1:27017/",  # mongodb://user:password@127.0.0.1:27017/
        "api_database_connection_timeout": 2000,  # miliseconds
        "api_database_name": "ohp_events"
    }


def network_configuration():
    """
    network configuration

    Returns:
        JSON/Dict network configuration
    """
    return {
        "store_network_captured_files": False,
        "real_machine_ip_address": socket.gethostbyname(socket.gethostname())
    }


def docker_configuration():
    """
    docker configuration

    Returns:
        JSON/Dict docker configuration
    """
    return {
        "virtual_machine_storage_limit": 0.5,  # Gigabyte
        "virtual_machine_container_reset_factory_time_seconds": hours(-1),  # -1 is equals to never reset!

    }


def user_configuration():
    """
        user configuration

    Returns:
        JSON/Dict user configuration
    """
    return {
        "language": "en",
        "default_selected_modules": "ftp/weak_password,ssh/weak_password,http/basic_auth_weak_password",
        "default_excluded_modules": None,
    }
```

## Modules Configuration
### Category Configuration `lib\modules\ftp\__init__.py`
every category (e.g. `ftp`, `http`, `ssh`) have their own configuration in `__init__.py`. feel free to customize them.

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-


def category_configuration():
    """
    category configuration

    Returns:
        JSON/Dict category configuration
    """
    return {
        "virtual_machine_name": "ohp_ftpserver",
        "virtual_machine_port_number": 21,
        "virtual_machine_internet_access": True,
        "real_machine_port_number": 21
    }
```

### Module Configuration `lib\modules\ftp\weak_password\__init__.py`
every module (e.g. `ftp/weak_password`) have their own configuration in `__init__.py`. feel free to customize them.
```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-


def module_configuration():
    """
    module configuration

    Returns:
        JSON/Dict module configuration
    """
    return {
        "username": "admin",
        "password": "admin"
    }
```

#### Use Multiple Module in the Same Category

To use multiple modules in the same category and avoid ports confliction, you must replace the `real_machine_port_number` by adding it to modules. you can replace **ANY** category configuration by adding the keys to the module configuration.

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-


def module_configuration():
    """
    module configuration

    Returns:
        JSON/Dict module configuration
    """
    return {
        "username": "admin",
        "password": "admin",
        "virtual_machine_port_number": 21
        # you can add anything in here to avoid the default category configuration
        # "virtual_machine_internet_access": False
    }
```

### Copy a File To Docker Image
Any module may require to copy a file/service/configuration in the image, the easiest way to do this in the framework, you can use docker `COPY` or `ADD` command in Dockerfile, but you must locate your all of files in `lib/category/module/files`.

```Dockerfile
# copy vsftpd.conf to /etc/vsftpd.conf
COPY files/vsftpd.conf /etc/vsftpd.conf
```

### Use Docker Options in Module Configuration

To use extra docker options for each container of each module it is possible now using extra_docker_options in the module configuration for each module.
For example as shown --volume can be used to share the volume between docker container and docker host.The other options can also be specified in the extra_docker_options and the container would be built according to the options mentioned for each module.

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-

def module_configuration():
    """
    module configuration

    Returns:
        JSON/Dict module configuration
    """
    return {
        "username": "root",
        "password": generate_token(16),
        "extra_docker_options": ["--volume " + os.getcwd()+"/tmp/:/root/logs/"],
        "module_processor": ModuleProcessor()
    }

```

### ModuleProcessor class for each module

In the module configuration for each module there is moduleprocessor class added which is used to grab the log the files obtained from the docker container or do some other needed process.
Now it is being used to store the logs obtained from the docker container regarding the honeypot activities into the database.

```python
#!/usr/bin/env python
# -*- coding: utf-8 -*-

class ModuleProcessor:
    """
    this is the processor to run after docker machine is up to grab the log files or do other needed process...
    """

    def __init__(self):
        self.kill_flag = False
        self.log_filename = 'tmp/ohp_ssh_strong_password_creds_logs.txt'
        self.log_filename_dump = 'tmp/ohp_ssh_strong_password_creds_logs.json'

    def processor(self):
        """
        processor function will be called as a new thread and will be die when kill_flag is True
        :return:
        """
        if os.path.exists(self.log_filename):
            os.remove(self.log_filename)  # remove if exist from past
        while not self.kill_flag:
            if os.path.exists(self.log_filename):
                os.rename(self.log_filename, self.log_filename_dump)
                data_dump = open(self.log_filename_dump).readlines()
                machine_name = network_configuration()["real_machine_identifier_name"]
                for data in data_dump:
                    data = json.loads(data)
                    insert_honeypot_events_from_module_processor(
                        data['ip'],
                        data['username'],
                        data['password'],
                        data['module_name'],
                        data['date'],
                        machine_name
                    )
                os.remove(self.log_filename_dump)
            time.sleep(0.1)

```

In this example it is copying the honeypot logs into an another file , then inserts into the database and sleeps for 0.1s.
