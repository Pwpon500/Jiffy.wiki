# Prerequisites

The webserver cookbook uses a data bag item to get a list of upstreams to load balance between. That must be created before a webserver can be created with Jiffy. The data bag items need to be in this format:

``` json
"id": "test_upstreams",
"hosts": [
    "172.30.100.150:80",
    "172.30.100.151:80"
]
```

# Load Balancer

Jiffy configures load balancers using nginx as a reverse proxy and keepalived to provided high availability. Below is an example of a load balancer configuration:

``` yaml
flavor: load-balancer

load-balancer:
    upstream_bag: srv_upstreams
    upstream_item: test_upstreams

webserver:
    vip: 172.30.100.62
    master: true
    server_name: example.com
    auth_pass: testpass
```

# Webserver

Jiffy also configures static webservers using nginx and keepalived. Below is an example of a webserver configuration:

``` yaml
flavor: webserver

webserver:
    repo: https://gitlab.jiffy.com/website.git
    vip: 172.30.100.120
    master: true
    server_name: jiffy.com
    auth_pass: testpass
```

## Argument Reference

The following arguments are supported for the `load-balancer` section:

* upstream_bag (String) - (Optional) data bag containing upstream item (defaults to `srv_upstreams`)
* upstream_item (String) - (Required) name of data bag item containing upstream hosts

The following arguments are supported for the `webserver` section:

* vip (String) - (Required) Shared IP for all of the webservers to use
* master (Boolean) - (Required) boolean indicating whether or not this webserver should be the primary webserver
* server_name (String) - (Required) server name for the webserver setup
* auth_pass (String) - (Required) Password for to join the high availability cluster
* repo (String) - (Required for webserver) Git repository from which to pull static content
