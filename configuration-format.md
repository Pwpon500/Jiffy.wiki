Jiffy uses YAML to define the settings for how virtual machines are deployed. The order of priority for configuration goes (from highest to lowest priority) Node Configuration, Global Configuration, and finally Default Configuration. This means that the Node and Global configurations can override Default, and Node can override global.

## Defaults

The defaults for nodes in Jiffy are stored in `data/conf/def_conf.yml` These hold some defaults that will help to get started.

## Global Configuration

By default, the global configuration for Jiffy should be stored in `/etc/jiffy/jiffy.yml` This should hold configuration options that will be generally common across all your nodes. Keep in mind these do not have to be common across all your nodes since you can override any global options in the node configuration. Here is an example of a global configuration:
``` yaml
chef:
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
* 