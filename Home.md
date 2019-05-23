# Jiffy

This is the documentation for the Jiffy project

## Prerequisites

On host:

* Golang v1.9+
* Ruby
* Terraform
* [Terraform libvirt provider](https://github.com/pwpon500/terraform-provider-libvirt)
* Libvirt v1.2.14+
* [Base VM images](/preparing-vms)

External:

* Chef server with organization and user created
* Provisioning group created with the proper knife-acl permissions (used for Terraform's validator-less bootstrapping): `knife acl add group provisioners containers clients create`
