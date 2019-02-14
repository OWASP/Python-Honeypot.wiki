### Run
#### Install Dependencies
* Install `Docker` on your OS (Linux), check `docker info` if it's working and enable!
* Install `libpcap-dev`, `libnet-dev`, `tshark`, `pip install -r requirements.txt`
* Blocking virtual machines internet is not working on Windows (Didn't test on Mac!)
#### Start
* use `python ohp.py` to start the containers and [default configuration](https://github.com/zdresearch/OWASP-Honeypot/blob/master/config.py).
* you must configure the database (**MongoDB**) and modify the [default configuration](https://github.com/zdresearch/OWASP-Honeypot/blob/master/config.py).

### Features

* Emulator (DOCKER/LXC)
* Multi OS Support
* Multi Python Version Support
* Secure Virtual Machine
* Automated Setup Process
* CLI/WebUI/API Available + Live Reporting
* Supporting Web/Network based Attacks
* Network Packet Analyzer (Basic/ ~~Advance~~ )
* ~~Hacker Activity Monitor~~
