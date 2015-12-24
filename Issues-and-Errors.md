## Kernel module not loaded

##### Error
```
VirtualBox is complaining that the kernel module is not loaded. Please
run `VBoxManage --version` or open the VirtualBox GUI to see the error
message which should contain instructions on how to fix this error.
```

##### Solution
Run `sudo /etc/init.d/vboxdrv setup`

After VirtualBox 5.0.10, the kernel recompilation is done with the command `sudo /sbin/rcvboxdrv setup`

## Name already exists

##### Error
```
A VirtualBox machine with the name '<name-of-virtual-machine>' already exists.
Please use another name or delete the machine with the existing
name, and try again.
```

##### Solution
Run `vagrant global-status` to see all enviroments, and `vagrant destroy <id>` to deletes unnused enviroments.

_or_

Open your Virtual Box and remove the Virtual Machine with same name.

_or_

Change the name of your virtual machine in Vagrantfile file:
```
	config.vm.provider "virtualbox" do |machine|
		machine.memory = 1024
		machine.name = "ubuntu-trusty64" # CHANGE THIS NAME
	end
```

_or_

Use `vagrant up --debug` to execute `up` with log.
Locate on results, your directory of virtual machines (look for line `Default machine folder`).
Access this with `cd <your-directory>` and delete the VM directory with `rm -Rf <vm-directory` (Use sudo if necessary).

## stdin

##### Error
`stdin: is not a tty warning`

##### Solution
Enable the line on Vagrantfile, removing the `#` character:   
`# config.ssh.shell = "bash -c 'BASH_ENV=/etc/profile exec bash'"`
