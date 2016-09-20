## Files and Directories Structure on Each TWIN Node

The below mentioned Tree structure is/should be present on each __TWIN Node__.

The Working Directory is `/home/pi/`

```		.
	├── bin
	│   ├── configuration.py
	│   ├── createSession.sh
	│   └── scheduleSend.py
	├── bsl
	│   ├── bslChecker.sh
	│   ├── leds.ihex
	│   ├── rplBR.ihex
	│   └── z1-bsl-nopic
	├── incoming
	│   ├── incomingChecker.sh
	│   ├── incomingData0.tar
	│   ├── incomingData1.tar
	│   ├── incomingData2.tar
	│      
	├── logFiles
	│   ├── bsl.log
	│   ├── incoming.log
	│   ├── paramiko.log
	│   ├── scheduler.log
	│   ├── session.log
	│   └── TWIN.log
	├── outgoing
	│   └── nodeName_batt.log
	├── routeTable.json
	├── TWIN                 ### TWIN Python Module
	│   ├── bucket.py
	│   ├── fountain.py
	│   ├── global_variables.py
	│   ├── __init__.py
	│   ├── main.py
	│   ├── route.py
	│   ├── Socket.py
	│   └── trickle.py
	├── TWIN.py
```

In order to be consistent, we have removed all redudant Folder from `/home/pi/` which
are generated with __Jessie__.

* Make the useful directories

		mkdir bin bsl incoming logFiles outgoing

----

		├── bin
	    	├── configuration.py
	    	├── createSession.sh
	    	└── scheduleSend.py
	 


The `bin/` folder contains:

* `configuration.py` : for checking the Incoming `.tar` file, parsing the `config.ini` file,
		 and extracting the dedicated `.ihex` file from the `.tar` to the `bsl/` folder. It also parses for a time parameter in the `config.ini` for triggering the Scheduling job for `scheduleSend.py`

* `createSession.sh`: is a bash executable script which gets triggered at reboot of the Pi. This
		file starts a __TMUX Session__ and triggers the respective scripts in detached mode.

* `scheduleSend.py`: is a Python script which takes care of sending data back to the respective 	Fountain using Python modules like __Paramiko__, __SCP__, and __Schedule__.


----

		├── bsl
	    	├── bslChecker.sh
	    	├── new.ihex  # some ihex received
	    	├── newer_1.ihex # some new file received
	    	└── z1-bsl-nopic


The `bsl/` folder stands for __BootStrapLoader__, uses the `z1-bsl-nopic` from [Contiki-OS](https://github.com/contiki-os/contiki) to upload the `.ihex` file on the __Z1__:

* `bslChecker`: is a bash executable script which using __inotify-tools__. The script constantly keeps tracking the `bsl` folder for incoming newer `.ihex`. If a new file is created, the file is uploaded on the __Z1__ using the `z1-bsl-nopic`

* `z1-bsl-nopic`: Obtained from [Zolertia's Tools for Contiki-OS](https://github.com/contiki-os/contiki/tree/release-2-7/tools/z1)

----

	    ├── incoming   
			├── incomingChecker.sh
			├── incomingData0.tar


The `incoming/` folder consists of:

* `checker`: is a bash executable script similar to `bslChecker.sh`. It also uses __inotify-tools__ to check for incoming new `.tar` files. If new file is detected, it triggers the `bin/configuration.py` script.

* `incomingData0.tar`: is a Dummy File, since the main code requires a check for a file. This can be created using:

		touch incoming/incomingData0.tar
	
	The `incomingDataX.tar` is an automatic template generated from the `TWIN` module.


----


		├── logFiles
		   	├── bsl.log
	   		├── incoming.log
	   		├── paramiko.log
	   		├── scheduler.log
	   		├── session.log
	   		└── TWIN.log


The `logFiles` folder consist of all the Log Files of all important processes on the Pi.

Remotely a user can parse the details of any of the above mentioned logs files using:

	ssh -l pi fe80::IPv6:LL:Node%wlan0 'cat logFiles/TWIN.log | grep "YYYY-MM-DD 12:2"'


----

		├── outgoing
	   	     └── nodeName_batt.log

The `outgoing/` folder consists of any important data being logged from the __Z1__. It will
be named according to the name of the __TWIN node__. For instance, a __TWIN Node__ named *Francium* would have `francium_batt.log`.

* `nodeName_batt.log` and the Whole `outgoing/` folder will be sent to the Neighbouring Fountain, from the script `scheduleSend.py`, Creating a timely back chain for data retrieval.

	
		TWIN NODE:1 		scp @ specified time         TWIN NODE:2 scp @ specified time
		((francium))	 =============================> ((uranium))  ==============>
			|- outgoing/                                     |- outgoing/
				|- francium_batt.log                             |- francium_batt.log
				                                                 |- uranium_batt.log



----

`routeTable.json`

this file will be automatically generated from the `TWIN` module. This file will store all the IPv6 Link Local Addresses of nearby neighbors and fountains. The content of the file looks similar to:

	{
		'fountain': fe80::IPLL:Node1%wlan0,
		'neighbors':[
			'fe80::IPLL:Node2%wlan0',
			'fe80::IPLL:Node3%wlan0',
			....
		]
	}

For remote access to this file, User can do the following:

	ssh -l pi fe80::IPLL:Node2%wlan0 'cat routeTable.json | python -m json.tool'

which will render the `.json` in a clear, readable format.


## Session Creation on Pi Boot 

Create a `crontab` with the `@reboot` tag for the `bin/createSession.sh`

    crontab -e

    ## Inside the crontab file

    @reboot /home/pi/bin/createSession.sh