1. __Trickle Algorithm__ implementation used from [SimpleRPL](https//github.com/tcheneau/SimpleRPL)
	
	* `trickle.py`

2. __Luby Transform Code__ implementation from Anson Ronsenthal: [LT-Code](https://github.com/anrosent/LT-Code)


3. __tmux__: [tmux GitHubRepo](https://github.com/tmux/tmux)


4. __Patch for WebIOPi Raspberry Pi -2__ : [PatchWebioPi](https://github.com/doublebind/raspi)


5. __SMCP command-line tool for CoAP__: [SMCP](https://github.com/darconeous/smcp)


6. __inotify-tools__: [inotify-tools Wiki](https://github.com/rvoicilas/inotify-tools/wiki)


7. __BootStrapLoader(BSL) for Zolertia-Z1__: [ContikiOS-Z1-BSL](https://github.com/contiki-os/contiki/tree/release-2-7/tools/z1)

8. __Schedule Python3 Module__: [schedule: Python Job Scheduling for Humans](https://github.com/dbader/schedule)

9. __Paramiko Python3 Module__: [Paramiko: The Leading Native Python SSHv2 Protocol Library](https://github.com/paramiko/paramiko)

 	* __Cryptography__: [Cryptography Package for Python](https://github.com/pyca/cryptography)

10. __SCP module for Paramiko__: [SCP for Paramiko](https://github.com/jbardin/scp.py)


## Installation

On each of the Raspberry Pis install the following:

1. Packages:

		sudo apt-get install figlet libssl-dev libffi-dev inotify-tools tmux

	* `libssl-dev` and `libffi-dev` will be required for using __Paramiko__

	* `figlet` is optional

2. Pip Modules:

		sudo pip3 install paramiko scp cryptography schedule lt-code