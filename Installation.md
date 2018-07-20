### Run
#### Install Dependencies
* Install `Docker` on your OS (Linux), check `docker info` if it's working and enable!
* Install `libpcap-dev`, `libnet-dev`, `tshark`, `pip install -r requirements.txt`
* Blocking virtual machines internet is not working on Windows (Didn't test on Mac!)
#### Start
* use `python ohp.py` to start the containers and [default configuration](https://github.com/zdresearch/OWASP-Honeypot/blob/master/config.py).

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



* for now to limit VM storage sizes change `/etc/init.d/docker` 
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

* to (add `--storage-opt dm.basesize=0.5G`)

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