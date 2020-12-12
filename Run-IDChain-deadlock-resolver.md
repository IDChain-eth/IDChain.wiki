# Run IDChain deadlock resolver
### Run IDChain service
- ##### Create Service File
	create a service file for the systemd as following. **/lib/systemd/system/idchain.service**
	update and add the following content in it.
	```
	[Unit]
	Description=idChain Node
	After=network.target auditd.service
	Wants=network.target
	[Service]
	WorkingDirectory=/path/to/datadir

	# Use this to join the idchain network as general node
	#ExecStart=/path/to/idchain/build/bin/geth --datadir /path/to/datadir --networkid 74

	# Use this to join the idchain network as validator
	# Replace VALIDATOR_ADDRESS with the address of validator
	# Replace EXTERNAL_IP with the external ip of validator
	ExecStart=/path/to/idchain/build/bin/geth --datadir /path/to/datadir --syncmode full --port 30329 --networkid 74 --gasprice 10000000000 --unlock VALIDATOR_ADDRESS --password /path/to/password.txt --mine --rpc --rpcapi "eth,clique,debug" --allow-insecure-unlock

	# Replace USER and GROUP with the user and group the service should run with
	User=USER
	Group=GROUP
	Restart=always
	RestartSec=5s

	[Install]
	WantedBy=multi-user.target
	Alias=idchain.service
	```
- ##### Enable Newly Added Service
	```
	$ sudo systemctl daemon-reload
	$ sudo systemctl enable idchain.service
	$ sudo systemctl start idchain.service
	```
### Run Deadlock Resolver service
- ##### Get the python script
	[deadlock_resolver.py](https://github.com/BrightID/IDChain/blob/release/1.9/deadlock_resolver.py)
	
- ##### Create Service File
	create a service file for the systemd as following. **/lib/systemd/system/deadlock-resolver.service**
	update and add the following content in it.
	```
	[Unit]
	Description=IDChain deadlock resolver
	After=network.target
	StartLimitIntervalSec=0
	[Service]
	Type=simple
	Restart=always
	RestartSec=1
	User=ubuntu
	ExecStart=/path/to/python3 -u /path/to/deadlock_resolver.py
	[Install]
	WantedBy=multi-user.target
	```
- ##### Enable Newly Added Service
	```
	$ sudo systemctl daemon-reload
	$ sudo systemctl enable deadlock-resolver.service
	$ sudo systemctl start deadlock-resolver.service