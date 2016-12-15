## Packages

On each of the Raspberry Pis the following are installed:

1. __APT-Packages__:

	* __tmux__: [tmux GitHubRepo](https://github.com/tmux/tmux)


	* __inotify-tools__: [inotify-tools Wiki](https://github.com/rvoicilas/inotify-tools/wiki)

	* __libssl-dev__ and __libffi-dev__ for __Paramiko__

	* __python3__, since __Jessie Lite__ does not have Python 3.4.2 pre-installed

		* __pip3__ for installing Python 3 pip modules

	* __pip__ for Python 2

		* __flask__ for running a HTTP based GPIO access

	* __figlet__

2. __Python pip Modules__:

	* __Schedule Python3 Module__: [schedule: Python Job Scheduling for Humans](https://github.com/dbader/schedule)

	* __Paramiko Python3 Module__: [Paramiko: The Leading Native Python SSHv2 Protocol Library](https://github.com/paramiko/paramiko)

 	* __Cryptography__: [Cryptography Package for Python](https://github.com/pyca/cryptography)

	* __SCP module for Paramiko__: [SCP for Paramiko](https://github.com/jbardin/scp.py)

	* __Luby Transform Code__ implementation from Anson Ronsenthal: [LT-Code](https://github.com/anrosent/LT-Code)