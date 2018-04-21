# Preparing VMs for Jiffy

Jiffy requires that base VM images be created so that Jiffy can then turn them into its specific VM flavors.

## Steps to prepare new VMs

* Install qemu-guest-agent and enable it
  * On alpine, change the init.d entry for qemu-guest-agent to use /dev/vport1p1
* Install curl and bash
* Install openssh-server, enable it, and enable root login
* Run this script to install chef on alpine:

``` bash
apk update && \
  apk add \
    ca-certificates \
    git \
    ruby \
    ruby-dev \
    build-base \
    perl \
    libffi-dev \
    bash \
    curl && \
  gem install --no-ri --no-rdoc \
    mixlib-shellout \
    chef \
    berkshelf \
    knife-supermarket \
    io-console && \
  apk del \
    bash \
    libffi-dev \
    perl \
    build-base && \
rm -rf /var/cache/apk/*
```
