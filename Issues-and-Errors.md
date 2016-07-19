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

## Shared Folders dont mount

##### Error
```
Vagrant was unable to mount VirtualBox shared folders. This is usually
because the filesystem "vboxsf" is not available. This filesystem is
made available via the VirtualBox Guest Additions and kernel module.
Please verify that these guest additions are properly installed in the
guest. This is not a bug in Vagrant and is usually caused by a faulty
Vagrant box. For context, the command attemped was:
set -e
mount -t vboxsf -o uid=`id -u vagrant`,gid=`getent group vagrant | cut -d: -f3` vagrant /vagrant
mount -t vboxsf -o uid=`id -u vagrant`,gid=`id -g vagrant` vagrant /vagrant
The error output from the command was:
mount: failed to parse mount options: No such file or directory
```

##### Solution

[This issue](https://github.com/mitchellh/vagrant/issues/3341#issuecomment-39015570)