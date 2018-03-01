Steps to prepare new VMs:
* Install qemu-guest-agent
  * On alpine, change the init.d entry for qemu-guest-agent to use /dev/vport1p1
* Install curl