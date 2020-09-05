### Run
#### Install Dependencies
* Install [Docker](https://docs.docker.com/engine/install/) on your OS, run `docker info` command line to see if it's up and running.
* Install `libpcap-dev`, `libnet-dev`, `tshark` (or wireshark, it includes tshark), 
* Install Python dependencies `pip install -r requirements.txt`, and if you want to develop this project you may also install the libs inside of `requirements-dev.txt`
* Known issue: Blocking virtual machines internet is not working on Windows
#### Start
* use `python ohp.py --help` to see the help menu, once you run the project, it will use the [default configuration](https://github.com/zdresearch/OWASP-Honeypot/blob/master/config.py).
* you must configure the database (**MongoDB**) and modify the [default configuration](https://github.com/zdresearch/OWASP-Honeypot/blob/master/config.py). You can use MongoDB on the same host too.
* You can run the API server on docker `docker-compose up`, it will install MongoDB and the requirements for API server automatically.

### Features

* Emulator (DOCKER/LXC)
* Multi OS Support
* Multi Python Version Support
* Secure Virtual Machine
* Automated Setup Process
* CLI/WebUI/API Available + Live Reporting
* Supporting Web/Network based Attacks
* Network Packet Analyzer (Basic/ ~~Advance~~ )
* Hacker Activity Monitor/Log Explorer
