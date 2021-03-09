# Pre-requisites
Initially, Captain was built as in-house tool, and requires that your infrastructure meets very specific requirements. In the future, I hope to allow other tools, or incorporate some of this functionality within Captain.

- At least one authoritative DNS server running PowerDNS
- At least one contiguous block of unallocated IP addresses for planes (Captain term for containers or nodes)
- phpIPAM set up with PowerDNS integration
- Proxmox, in cluster configuration
- RabbitMQ in cluster or standalone configuration (bootstrap script coming soon)

Where you deploy Captain depends on your network configuration. Captain requires direct SSH access to any planes that are provisioned. If you use the SDN extension in Proxmox, Captain must be have network access to that SDN network. If Proxmox containers are set up to use the hypervisor network (e.g. vmbr0), Captain can be deployed anywhere on the network, so long as there isn't a firewall blocking access.

# Setup
## Proxmox Cluster
[todo]

If you choose to use the SDN approach, you will need to provision a router of some kind to give your planes access to the internet. The author of Captain recommends VyOS, but you can choose any router OS that fits your needs.
## PowerDNS
[todo]
## phpIPAM
[todo]
## RabbitMQ
[todo]
## etcd
[todo]
## Bootstrapping Your First Builder Node
[todo]