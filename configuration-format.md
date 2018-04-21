Jiffy uses YAML to define the settings for how virtual machines are deployed. The order of priority for configuration goes (from highest to lowest priority) Node Configuration, Global Configuration, and finally Default Configuration. This means that the Node and Global configurations can override Default, and Node can override global.

## Defaults

The defaults for nodes in Jiffy are stored in `data/conf/def_conf.yml` These hold some defaults that will help to get started.

## Global Configuration

By default, the global configuration for Jiffy should be stored in `/etc/jiffy/jiffy.yml` This should hold configuration options that will be generally common across all your nodes. Keep in mind these do not have to be common across all your nodes since you can override any global options in the node configuration. Here is an example of a global configuration:

``` yaml
chef:
    enabled: true
    server: https://example.com/organizations/jiffy
    user_name: jiffy
    user_key: /opt/terraform/chef/jiffy.pem
    ssl_verify: false
    recreate_client: true
    run_list:
        - install::default

image:
    location: /data/drive1/debian9.qcow2
    user: root
    password: debbase
    id: debian9-base

memory: 1024
vcpu: 1
pool: drive1

network:
    mode: bridge
    bridge: vmbr100
    id: vmbr100
```

## Node Configuration

The node configuration file has the highest priority, so the settings in the node configuration can override any other settings. this file should be in your working directory so that you can call Jiffy directly on the file without any directories predicating it. For example, `jiffy create node_conf.yml` is correct while `jiffy create directory/node_conf.yml` is not. Here is an example of a node configuration:

``` yaml
name: jiffy-test
flavor: generic
pass_hash: $1$GlI5CHXg$VtEtQUo/CJto0Q5MbIXaB1
global_conf: doc/global_conf.yml

interfaces:
    eth0:
        proto: static
        addr: 172.30.100.100
        netmask: 255.255.255.0
        gateway: 172.30.100.1
```

## Argument Reference

The following arguments are supported:

* name (string) - (Required) Name of node to be created
* pass_hash (string) - (Required) - Hash of desired node password. Can be generated using the [openssl command](https://unix.stackexchange.com/questions/81240/manually-generate-password-for-etc-shadow)
* flavor (string) - (Optional) Flavor of node to be created (defaults to `generic`)
* global_conf (string) - (Optional) Path to global configuration (defaults to /etc/jiffy/jiffy.yml)
* memory (integer) - (Optional) Size of memory in MB (defaults to 1024)
* vcpu (integer) - (Optional) Number of cores to grant the virtual machine (defaults to 1)
* pool (string) - (Optional) Storage pool for virtual machine image (defaults to default libvirt storage pool)
* interfaces (list) - (Optional) List of interfaces to configure (defaults to eth0 using dhcp)
  * interface name (string) - (Required) Name of interface
    * proto (string) - (Required) Protocol of network interface (dhcp/static)
    * addr (string) - (Optional) IPv4 address of interface
    * netmask (string) - (Optional) Netmask on interface
    * gateway (string) - (Optional) Gateway for interface
* network (list) - (Optional) Network for virtual machine to run in (defaults to nat on 192.168.0.0/24)
  * id (string) - (Required) Unique identifier for network
  * mode (string) - (Optional) Type of network (nat/route/bridge) (defaults to nat)
  * bridge (string) - (Optional) Name of predefined bridge to use. Required for bridge network mode
  * addresses (string) - (Optional) Prefix for addresses to distribute to virtual machines (defaults to 192.168.0.0/24)
* image (list) - (Required) Image to build virtual machines off of
  * id (string) - (Required) Unique ID for this base image
  * location (string) - (Required) Absolute location of virtual machine image
  * user (string) - (Required) User with sudo privileges to use to log in
  * password (string) - (Required) Password for user
* chef (list) - (Optional) Settings for chef server. Required for any image flavor other than generic.
  * enabled (boolean) - (Optional) Whether or not Chef is enabled (defaults to false)
  * server (string) - (Required) URL for Chef server
  * user_name (string) - (Required) Name of user to use to bootstrap virtual machines
  * user_key (string) - (Required) Absolute path to key for Chef user
  * ssl_verify (boolean) - (Optional) Verify the server's ssl certificate (defaults to true)
  * recreate_client (boolean) - (Optional) Delete any existing nodes with conflicting names before running chef-client (defaults to false)
  * run_list (list) - (Required) List of all recipes to run (cookbook::recipe)

