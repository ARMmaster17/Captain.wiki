# Examples
## Dummy Driver
This driver does not connect to any real hypervisor or management platform. This is great for local development of ATC, or evaluating the Captain stack.
```
defaults:
  publickey: ""
  network:
    nameservers: 8.8.8.8 8.8.4.4
    searchdomain: ""
    gateway: 10.1.0.1
    mtu: 1450
    cidr: 16
    blocks:
      - 10.1.5.0/24
  image: debian-10
config:
  drivers:
    provisioners:
      - dummy
  api:
    port: 5000
  images:
    debian-10:
      dummy: notrealpath
```

## Proxmox Cluster
```
defaults:
  publickey: ""
  network:
    nameservers: 8.8.8.8 8.8.4.4
    searchdomain: example.lab
    gateway: 10.1.0.1
    mtu: 1450
    cidr: 16
    blocks:
      - 10.1.5.0/24
  image: debian-10
config:
  drivers:
    provisioners:
      - proxmoxlxc
  api:
    port: 5000
  images:
    debian-10:
      proxmoxlxc: pve-image:vztmpl/debian-10-standard_10.7-1_amd64.tar.gz
drivers:
  provisioners:
    proxmoxlxc:
      url: https://proxmox1.example.lab:8006
      forcessl: false
      defaultnode: proxmox1
      diskstorage: pve-store
      publicnetwork: vmbr3
```