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
```
```
nmcli connection up eth0
```
```
nmcli connection modify cloudbr0 ipv4.addresses '192.168.65.250/24' ipv4.gateway '192.168.65.1' ipv4.dns '192.168.65.1 8.8.8.8' ipv4.method manual
```
```
nmcli connection up cloudbr0
```
> **SELinux**
_In an ideal environment, selinux should be set to enforcing and the necessary selinux policies are created to allow the services to run. For this guide, we will set selinux to permissive mode. This will allow us to install and configure the services without having to worry about selinux policies._

To configure SELinux to be permissive in the running system we need to run the following command:
```
vi /etc/selinux/config
```
Set as follows:
```
SELINUX=permissive
```
> **NTP (Chrony)**
_NTP configuration is a necessity for keeping all of the clocks in your cloud servers in sync. However, NTP is not installed by default. So we’ll install and and configure NTP at this stage. Installation is accomplished as follows:_
```
dnf -y install chrony
```
_The actual default configuration is fine for our purposes, so we merely need to enable it and set it to start on boot as follows:_
```
systemctl enable chronyd
systemctl start chronyd
```
> **Disable Firewall**
```
systemctl stop firewalld
systemctl disable firewalld
```
> **Configuring the CloudStack Package Repository**
_To add the CloudStack repository, create /etc/yum.repos.d/cloudstack.repo and insert the following information._
```
vi /etc/yum.repos.d/cloudstack.repo
```
```
[cloudstack]
name=cloudstack
baseurl=http://download.cloudstack.org/centos/$releasever/4.20/
enabled=1
gpgcheck=0
```
### **NFS**
_ Our configuration is going to use NFS for both primary and secondary storage. We are going to go ahead and setup two NFS shares for those purposes. We’ll start out by installing nfs-utils._
```
dnf -y install nfs-utils
```
_We now need to configure NFS to serve up two different shares. This is handled in the /etc/exports file. You should ensure that it has the following content:_
```
vi /etc/exports
```
```
/export/secondary *(rw,async,no_root_squash,no_subtree_check)
/export/primary *(rw,async,no_root_squash,no_subtree_check)
```
```
exportfs -a
```
> We’ll go ahead and create those directories and set permissions appropriately on them with the following commands:
```
mkdir -p /export/primary
```
```
mkdir -p /export/secondary
```
> NFSv4 requires that domain setting matches on all clients. In our case, the domain is “local”, so ensure that the domain setting in /etc/idmapd.conf is uncommented and set as follows:
```
vi /etc/idmapd.conf
```
```
Domain = local
```
> We now need to configure the nfs service to start on boot and actually start it on the host by executing the following commands:
```
systemctl enable rpcbind
```
```
systemctl enable nfs-server
```
```
systemctl start rpcbind
```
```
systemctl start nfs-server
```
### Database Installation and Configuration
> We’ll start with installing MySQL and configuring some options to ensure it runs well with CloudStack.
```
dnf -y install mysql-server
```
> **Edit the config file**
```
vi /etc/my.cnf.d/mysql-server.cnf
```
 _we need to add the following options to the [mysqld] section:_
```
innodb_rollback_on_timeout=1
innodb_lock_wait_timeout=600
max_connections=350
log-bin=mysql-bin
binlog-format = 'ROW'
```
> Now that MySQL is properly configured we can start it and configure it to start on boot as follows:
```
systemctl enable mysqld
systemctl start mysqld
```
### Installation
_We are now going to install the management server. We do that by executing the following command:_
```
dnf -y install cloudstack-management
```
> To initialize cloudstack DB run following commands:
```
cloudstack-setup-databases cloud:password@localhost --deploy-as=root
```
> Now run folowing commands to setup and initialize cloudstack management
```
cloudstack-setup-management
systemctl enable cloudstack-management
systemctl start cloudstack-management
```
**System Template Setup**
_Execute the following script:_
```
/usr/share/cloudstack-common/scripts/storage/secondary/cloud-install-sys-tmplt -m /export/secondary -u http://download.cloudstack.org/systemvm/4.20/systemvmtemplate-4.20.1-x86_64-kvm.qcow2.bz2 -h kvm -F
```
To get access to CloudStack’s web interface, merely point your browser to the IP address of your machine e.g. **http://192.168.65.250:8080/client**

***
##  KVM Setup and Installation
**Installation**
_Installation of the KVM agent is trivial with just a single command, but afterwards we’ll need to configure a few things._
```
dnf -y install cloudstack-agent
```
**KVM Configuration**
_We have two different parts of KVM to configure, libvirt, and QEMU._

`QEMU Configuration`
We need to edit the QEMU VNC configuration. This is done by editing /etc/libvirt/qemu.conf and ensuring the following line is present and uncommented.
```
vi /etc/libvirt/qemu.conf
```
```
vnc_listen=0.0.0.0
```
> **Libvirt Configuration**
_CloudStack uses libvirt for managing Instances. Therefore it is vital that libvirt is configured correctly. Libvirt is a dependency of cloud-agent and should already be installed._
> edit the following
```
vi /etc/libvirt/libvirtd.conf
```
**Set the following parameters:**
```
listen_tls = 0
listen_tcp = 1
tcp_port = "16509"
auth_tcp = "none"
mdns_adv = 0
```
Turning on “listen_tcp” in libvirtd.conf is not enough, we have to change the parameters as well we also need to modify /etc/sysconfig/libvirtd:
```
vi /etc/sysconfig/libvirtd
```
Uncomment the following line:
```
LIBVIRTD_ARGS="--listen"
```
> **As of EL8, we’ll have to do the socket masking:**
```
systemctl mask libvirtd.socket libvirtd-ro.socket libvirtd-admin.socket libvirtd-tls.socket libvirtd-tcp.socket
```
> **Restart libvirt**
```
systemctl restart libvirtd
```
_For the sake of completeness, you should check if KVM is running OK on your machine (you should see kvm_intel or kvm_amd modules shown as loaded):_
```
lsmod | grep kvm
```
it should show :

kvm_intel              55496  0
kvm                   337772  1 kvm_intel