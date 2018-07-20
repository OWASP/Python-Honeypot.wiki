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

usage: Nettacker [-m SELECTED_MODULES] [-x EXCLUDED_MODULES]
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

![image_2018-07-17_01-48-26](https://user-images.githubusercontent.com/7676267/42784742-63f95a2e-8965-11e8-8d64-435f6182dcf2.png)

### `config.py`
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

### `lib\modules\ftp\__init__.py`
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

### `lib\modules\http\__init__.py`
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
        "virtual_machine_name": "ohp_httpserver",
        "virtual_machine_port_number": 80,
        "virtual_machine_internet_access": True,
        "real_machine_port_number": 80
    }
```

### `lib\modules\ssh\__init__.py`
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
        "virtual_machine_name": "ohp_sshserver",
        "virtual_machine_port_number": 22,
        "virtual_machine_internet_access": True,
        "real_machine_port_number": 22
    }
```