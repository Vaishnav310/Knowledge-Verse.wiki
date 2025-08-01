# Cloudstack **4.20** Quick Installation Guide
This is the Apache CloudStack installation guide.This guide will focus on building a CloudStack cloud using KVM on an EL8 distro , here we can use Rocky 8 or Alma-Linux
## Management Server Setup Overview

> It is always wise to update the system before starting:
```
dnf -y upgrade
```
> Network config:
``create an "empty” bridge, add eth0 to the bridge, set static IP and reactivate the whole configuration``
```
nmcli connection add type bridge con-name cloudbr0 ifname cloudbr0
```
```
nmcli connection modify eth0 master cloudbr0
nmcli connection up eth0
nmcli connection modify cloudbr0 ipv4.addresses '172.16.10.2/24' ipv4.gateway '172.16.10.1' ipv4.dns '8.8.8.8' ipv4.method manual && nmcli connection up cloudbr0