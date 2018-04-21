# Commands

Jiffy has three commands: create, plan, and destroy. These commands are largely just wrappers for the equivalent Terraform commands, so for some more information, the Terraform docs will be included.

These examples will use the following node_conf.yml

``` yaml
name: jiffy-test
flavor: generic
pass_hash: $1$GlI5CHXg$VtEtQUo/CJto0Q5MbIXaB1

interfaces:
    eth0:
        proto: static
        addr: 172.30.100.120
        netmask: 255.255.255.0
        gateway: 172.30.100.1

chef:
    run_list:
        - install::default
```

## Plan

The plan command you to see exactly what will happen when the create command is issued. If you are doing sensitive deployments, use the plan command to make sure your actions will not interrupt any production virtual machines.

``` none
root@jiffy-host Tue Apr 17 14:00:18 EDT 2018
 /o/j/test > jiffy plan node_conf.yml

Initializing provider plugins...

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
Refreshing Terraform state in-memory prior to plan...
The refreshed state will be used to calculate this plan, but will not be
persisted to local or remote state storage.


------------------------------------------------------------------------

An execution plan has been generated and is shown below.
Resource actions are indicated with the following symbols:
  + create

Terraform will perform the following actions:

  + libvirt_domain.jiffy-test
      id:                               <computed>
      arch:                             "x86_64"
      console.#:                        "1"
      console.0.target_port:            "0"
      console.0.target_type:            "serial"
      console.0.type:                   "pty"
      disk.#:                           "1"
      disk.0.%:                         <computed>
      emulator:                         "/usr/bin/qemu-system-x86_64"
      machine:                          "pc"
      memory:                           "1024"
      name:                             "jiffy-test"
      network_interface.#:              "1"
      network_interface.0.addresses.#:  <computed>
      network_interface.0.bridge:       "vmbr100"
      network_interface.0.hostname:     <computed>
      network_interface.0.mac:          <computed>
      network_interface.0.network_id:   <computed>
      network_interface.0.network_name: <computed>
      running:                          "true"
      vcpu:                             "1"

  + libvirt_volume.base-debian9-base
      id:                               <computed>
      name:                             "debian9-base"
      pool:                             "drive1"
      size:                             <computed>
      source:                           "file:///data/drive1/debian9.qcow2"

  + libvirt_volume.vol-jiffy-test
      id:                               <computed>
      base_volume_id:                   "${libvirt_volume.base-debian9-base.id}"
      name:                             "vol-jiffy-test"
      pool:                             "drive1"
      size:                             <computed>


Plan: 3 to add, 0 to change, 0 to destroy.

------------------------------------------------------------------------

Note: You didn't specify an "-out" parameter to save this plan, so Terraform
can't guarantee that exactly these actions will be performed if
"terraform apply" is subsequently run.
```

Terraform documentation:
<https://www.terraform.io/docs/commands/plan.html>

## Create

Create shows the same plan as the plan command, but it asks if you would like to apply these commands at the end of the plan. Type `yes` if you want to apply the command. This is analogous to the `terraform apply` command.

``` none
root@jiffy-host Tue Apr 17 14:00:22 EDT 2018
 /o/j/test > jiffy create node_conf.yml 

Initializing provider plugins...

Terraform has been successfully initialized!

...

Plan: 3 to add, 0 to change, 0 to destroy.

Do you want to perform these actions?
  Terraform will perform the actions described above.
  Only 'yes' will be accepted to approve.

  Enter a value: yes
```

## Destroy

The destroy command shows a destroy plan for the volume, base volume, and domain for your virtual machine. If you accept the plan, it will destroy everything.

``` none
root@jiffy-host Tue Apr 17 14:11:18 EDT 2018
 /o/j/test > jiffy destroy node_conf.yml

Initializing provider plugins...

Terraform has been successfully initialized!

You may now begin working with Terraform. Try running "terraform plan" to see
any changes that are required for your infrastructure. All Terraform commands
should now work.

If you ever set or change modules or backend configuration for Terraform,
rerun this command to reinitialize your working directory. If you forget, other
commands will detect it and remind you to do so if necessary.
libvirt_volume.base-debian9-base: Refreshing state... (ID: /data/drive1/debian9-base)
libvirt_volume.vol-jiffy-test: Refreshing state... (ID: /data/drive1/vol-jiffy-test)
libvirt_domain.jiffy-test: Refreshing state... (ID: 4b43b39d-fafb-4903-ae53-cc18c55eed46)

An execution plan has been generated and is shown below.
Resource actions are indicated with the following symbols:
  - destroy

Terraform will perform the following actions:

  - libvirt_domain.jiffy-test

  - libvirt_volume.base-debian9-base

  - libvirt_volume.vol-jiffy-test


Plan: 0 to add, 0 to change, 3 to destroy.

Do you really want to destroy?
  Terraform will destroy all your managed infrastructure, as shown above.
  There is no undo. Only 'yes' will be accepted to confirm.

  Enter a value: yes
```