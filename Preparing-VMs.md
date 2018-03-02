Steps to prepare new VMs:
* Install qemu-guest-agent and enable it
  * On alpine, change the init.d entry for qemu-guest-agent to use /dev/vport1p1
* Install curl and bash
* Install openssh-server, enable it, and enable root login