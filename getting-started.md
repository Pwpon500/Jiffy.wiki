# Getting Started with Jiffy

Before starting, be sure you have fulfilled all the requirements on the [home page](/home).

## Installing Jiffy

To install Jiffy, either use `gem build` to build it yourself, or obtain the gem from the releases. Then, use `gem install` to install the gem on your servers.

## Setting up configuration files

Jiffy uses two configuration files, `/etc/jiffy/jiffy.yml` for global configuration, and a local file used to store the configuration for each node. The global config file holds a default set of all values you want your nodes to have. This can be any set of values that fit the [configuration format](/configuration-format). Here is an example set of global config values:

``` yaml
chef:
    server: https://<your_server_here>/organizations/jiffy
    user_name: jiffy
    user_key: /opt/terraform/chef/jiffy.pem
    ssl_verify: false
    recreate_client: true
    run_list:
        - install::default
    enabled: true

image:
    location: /data/drive1/debian9.qcow2
    user: root
    password: debbase
    id: debian9-base
    pool: drive1

memory: 1024
vcpu: 1
pool: drive1

network:
    id: vmbr100
    mode: bridge
    bridge: vmbr100
```

Any of these values can be overriden in your local config for each node. Node configurations should be kept in their own folder. Folder structure can look something like this:

``` yaml
jiffy_configs:
    vm_1:
        node_conf.yml
    vm_2:
        node_conf.yml
```

It is reccomended to back up all these values to version control so that all VMs can be easily recreated if lost.

A node configuration contains any configuration details either not covered in the global config or configuration details you want to be different from the global config. Here is an example node configuration for a generic vm:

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

## Creating the Virtual Machine

Finally, we can create the virtual machine. For more info on the commands, you can visit the [commands page](/commands).

``` none
root@jiffy-host Mon Apr 23 21:12:27 EDT 2018
 /o/j/test > jiffy create node_conf.yml
```

## Destroying the Virtual Machine

To destroy the virtual machine and its resources, call the same command with `destroy` instead of `create`

``` none
root@jiffy-host Mon Apr 23 21:12:27 EDT 2018
 /o/j/test > jiffy destroy node_conf.yml
```
