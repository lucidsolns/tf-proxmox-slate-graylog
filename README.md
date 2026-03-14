# Terraform Proxmox Flatcar VM

A docker compose based Graylog instance, on a Flatcar VM running on Proxmox.


**Note:** This configuration excludes a reverse proxy with TLS offload. This is all
handled elsewhere.

# Storage

The following storage is required to implement the GreyLog instance:

1. datanode 
1. data for the server
1. mongodb data
1. mongodb configuration db




# Links

- https://go2docs.graylog.org/current/downloading_and_installing_graylog/graylog_and_docker.htm
- https://graylog.org/
- https://registry.terraform.io/modules/lucidsolns/flatcar-vm/proxmox/latest
- https://github.com/lucidsolns/terraform-proxmox-flatcar-vm