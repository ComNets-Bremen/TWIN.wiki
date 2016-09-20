# Tools Used on TWIN node

1. SSH (Secure Shell) / SCP (Secure Copy)

2. TMUX (Terminal Multiplexer)

3. Inotify-Tools


## SSH

__SSH(Secure Shell)__ is used for remote login into the TWINs. By default [__OpenSSH__](www.openssh.com) will be available on the Raspberry Pis.

In order to create a *Headless-SSH* entry (without entering password everytime on Login) on your Laptop follow [this Documentation](https://www.raspberrypi.org/documentation/remote-access/ssh/passwordless.md)

Once the key is generated everytime a new TWIN is setup and ready to be deployed the following command will give the user *headless login*

	ssh-copy-id pi@IPv6:LL:addr%wlan0

You will need to give the password once again, but upon next login, you wont require it.

SSH can also be used to to trigger commands without loging into the Pi individually

	ssh -l pi fe80::IPv6:LL:NODE%wlan0 'python myScript.py'

The output of `myScript.py` will also be printed on the terminal unless the user presses <kbd>CTRL</kbd>+<kbd>C</kbd>

__Note__: the `%wlan0` should always be used with the __IPv6__ address since without the interface the address will not be detected.


### SCP (Secure Copy)

__SCP__ is used to transfer files over the Ad-Hoc network to individual Pis. SCP is a part of [__OpenSSH__](www.openssh.com
) and no additional installations are required.

In order to a file to a Pi the following command can be used:

	scp myFile pi@[fe80::IPv6:LL:Addr%wlan0]: /path/to/folder/on/pi

The above mentioned path, and the IPv6 address in `[]` are essential for transfering files with LL addresses


## TMUX

[__TMUX__](https://tmux.github.io/) is a powerful tool to attach and detach important processes or scripts running on the TWIN. Log files are maintained on the TWIN if there have been some failures but if the user wants to check the functioning of a script which is running in detached or background mode than this tool provides a wide range of utility.

To install __tmux__ on Raspberry Pis:

	sudo apt-get install tmux

If `myScript.py` is a script which keeps running for a long time and if it needs to accessed by the user than the following command lines can be used to detach/attach the process:

* create a new session for your script

		$ tmux new-session -d -s nameOfMySession './myScript.py'

* to check the list of all running sessions

		$ tmux ls

* to attach to a certain session

		$ tmux attach -t nameOFSession

* once attached you can observe your process, in order to come out of the session use the following keys: <kbd>CTRL</kbd>+<kbd>B</kbd>+<kbd>D</kbd>

* in order to remove the session

		$ tmux kill-session -t nameOfSession

In order to have more automated TWIN nodes it is suggested to use create a new session for a __bash__ script and place it in the `crontab` file of the Pi. This automatically triggers the session on bootup. 

We use `tmux sessions` to trigger the `TWIN` code, activate the Parsing of incoming files, and uploading the respective data on __Z1__. The code can be found [Here](https://github.com/ComNets-Bremen/TWIN/blob/master/Scripts/)

## Inotify-Tools
[__Inotify-Tools__](https://github.com/rvoicilas/inotify-tools/wiki) is a tool used for monitoring changes in the filesystem. It is used on the TWIN particularly upload a file on to the __Zolertia-Z1__ when a new __.ihex(Intel HEX) file__ is placed inside a specified folder. We use this tool within a __bash__ script which furthermore triggers the __Z1-BootStrapLoader__ to upload the code on the sensor node. 

The complete Codes can be Found [Here](https://github.com/ComNets-Bremen/TWIN/blob/master/Scripts/)


	



