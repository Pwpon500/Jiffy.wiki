Jiffy can configure both DMVPN hubs and clients. Below are YAML examples for each:

``` yaml
flavor: dmvpn-hub

chef:
  validator_name: jiffy-validator
  validator_location: /etc/jiffy/jiffy-validator.pem

dmvpn:
  routes:
    - - 192.168.168.0/24
      - 100.127.1.2
  tunnel:
    addr: 100.127.1.1
    netmask: 255.255.255.0
  gre_key: 1234
  data_bag_secret: /path/to/secret
```

``` yaml
flavor: dmvpn-client

chef:
  validator_name: jiffy-validator
  validator_location: /etc/jiffy/jiffy-validator.pem

dmvpn:
  is_cisco: false
  map: 100.127.1.1/24
  hub_ip: 172.30.100.112
  gre_key: 1234
  routes:
    - - 10.0.0.0/24
      - 100.127.1.1
  tunnel:
    addr: 100.127.1.2
    netmask: 255.255.255.0
  gre_key: 1234
  data_bag_secret: /path/to/secret
```

## Argument Reference
The following arguments are supported for the `dmvpn` section:
* id (string) - (Optional) router-id for VM (defaults to eth0 ip)
* is_cisco (boolean) - (Optional) Whether or not the hub to connect to is a cisco router (defaults to `false`)
* map (string) - (Required for dmvpn-client) The tunnel IP and prefix for the DMVPN hub
* hub_ip (string) - (Required for dmvpn-client) The physical interface IP of DMVPN hub
* gre_key (string) - (Required) Authentication key for the gre tunnel
* routes (list) - (Required) List of static routes to send through the hub or clients
* tunnel (list) - (Required) The interface properties of the gre tunnel
  * addr (string) - (Required) Address of gre tunnel
  * netmask (string) - (Required) Netmask for gre tunnel
