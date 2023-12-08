
![ohm](https://github.com/roshra/raspberrypi_k8cluster/assets/18592929/437026fe-de71-4693-88fd-d1ba7255cad2)

# Welcome to the raspberrypi_k8cluster wiki!
Welcome to my page where I am building my own Raspberry Pi Cluster on Ubuntu Operating System called Lunar Lobster version 23.04 for Fun and learning 

## Node Hardware 
## Operating System
I am using a Ubuntu Operating System called Lunar Lobster version 23.04 on all Nodes
## Cluster Case
## Router
## HDMI Switch
## Ethernet Cables
## Display Cables
## Power Cables 

# How to install Operating System 
# What all Operating System Installs & Configures 
* Ubuntu Operating System called Lunar Lobster version 23.04 when installed , automatically requests 
* user name , password , Node Name Details 
* Once Operating System is installed then go to Network symbol , top right hand corner and click WiFi to choose your home WiFi 

# Enable SSH
* sudo apt update 
* sudo apt install openssh-server
* sudo systemctl status ssh
<pre>○ ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; <span style="color:#D7D75F"><b>disabled</b></span>; preset: <span style="color:#26A269"><b>enabled</b></span>)
    Drop-In: /etc/systemd/system/ssh.service.d
             └─00-socket.conf
     Active: inactive (dead)
TriggeredBy: <span style="color:#26A269"><b>●</b></span> ssh.socket
       Docs: man:sshd(8)
             man:sshd_config(5)
</pre>

* sudo systemctl start ssh 
* systemctl status ssh
<pre><span style="color:#26A269"><b>●</b></span> ssh.service - OpenBSD Secure Shell server
     Loaded: loaded (/lib/systemd/system/ssh.service; <span style="color:#26A269"><b>enabled</b></span>; preset: <span style="color:#26A269"><b>enabled</b></span>)
    Drop-In: /etc/systemd/system/ssh.service.d
             └─00-socket.conf
     Active: <span style="color:#26A269"><b>active (running)</b></span> since Sun 2023-08-27 09:59:09 IST; 2min 57s ago
TriggeredBy: <span style="color:#26A269"><b>●</b></span> ssh.socket
       Docs: man:sshd(8)
             man:sshd_config(5)
   Main PID: 6226 (sshd)
      Tasks: 1 (limit: 8692)
     Memory: 1.5M
        CPU: 100ms
     CGroup: /system.slice/ssh.service
             └─<span style="color:#8A8A8A">6226 &quot;sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups&quot;</span>

Aug 27 09:59:09 node2 systemd[1]: Starting ssh.service - OpenBSD Secure Shell server...
Aug 27 09:59:09 node2 sshd[6226]: Server listening on :: port 22.
Aug 27 09:59:09 node2 systemd[1]: Started ssh.service - OpenBSD Secure Shell server.
</pre>

* sudo systemctl enable ssh 
<pre>Synchronizing state of ssh.service with SysV service script with /lib/systemd/systemd-sysv-install.
Executing: /lib/systemd/systemd-sysv-install enable ssh
Created symlink /etc/systemd/system/sshd.service → /lib/systemd/system/ssh.service.
Created symlink /etc/systemd/system/multi-user.target.wants/ssh.service → /lib/systemd/system/ssh.service.
</pre>

# Generate SSH Keys

## Issue command ssh-keygen 

<pre>Generating public/private rsa key pair.
Enter file in which to save the key (/home/demo/.ssh/id_rsa):
Enter passphrase (empty for no passphrase):
Enter same passphrase again:
Output
Your identification has been saved in /root/.ssh/id_rsa.
Your public key has been saved in /root/.ssh/id_rsa.pub.
The key fingerprint is:
8c:e9:7c:fa:bf:c4:e5:9c:c9:b8:60:1f:fe:1c:d3:8a root@here
The key's randomart image is:
+--[ RSA 2048]----+
|                 |
|                 |
|                 |
|       +         |
</pre>

## Copy SSH keys to all nodes from node1 
<pre>
node1
ssh-copy-id rosh@192.168.0.181
ssh-copy-id rosh@192.168.0.182
ssh-copy-id rosh@192.168.0.183
ssh-copy-id rosh@192.168.0.184
ssh-copy-id rosh@192.168.0.185
</pre>

# Installing Ansible

## Add Ansible Repository
<pre>sudo apt-add-repository ppa:ansible/ansible </pre>

## Refresh System Packages
<pre>sudo apt update</pre>

## Install Ansible Software
<pre>sudo apt install ansible</pre>

## Setting up Inventory file 
Set up the inventory file that contains information about the hosts that you are going to manage with Ansible on Control Plane node

### Edit contents of /etc/ansible/hosts on Control Plane node
Group Name = Servers has three Servers in it namely node1, node2 and node3 
[all:vars]= subgroup ensures all hosts uses /usr/bin/python3  
<pre>
Edit the file 
/etc/ansible/hosts
[servers]
node2 ansible_host=192.168.0.181
node3 ansible_host=192.168.0.182
node4 ansible_host=192.168.0.183
node5 ansible_host=192.168.0.184
node6 ansible_host=192.168.0.185

[all:vars]
ansible_python_interpreter=/usr/bin/python3

</pre>

### Ansible requires the locale encoding to be UTF-8; Detected ISO8859-1
<pre>
rosh@node1:~$ sudo ansible-inventory --list -y
ERROR: Ansible requires the locale encoding to be UTF-8; Detected ISO8859-1.
</pre>

### export LC_ALL="en_US.UTF-8"
vim to all three locations and add this line: export LC_ALL="en_US.UTF-8"
<pre>
sudo vim ~/.bashrc
sudo vim ~/.profile
sudo vim /etc/environment
source ~/.bashrc
source ~/.profile
</pre>

### Check Ansible Inventory on Control Plane node
sudo ansible-inventory --list -y
<pre>

all:
  children:
    servers:
      hosts:
        node1:
          ansible_host: 192.168.0.181
          ansible_python_interpreter: /usr/bin/python3
        node2:
          ansible_host: 192.168.0.182
          ansible_python_interpreter: /usr/bin/python3
        node3:
          ansible_host: 192.168.0.183
          ansible_python_interpreter: /usr/bin/python3
        node4:
          ansible_host: 192.168.0.184
          ansible_python_interpreter: /usr/bin/python3
        node5:
          ansible_host: 192.168.0.185
          ansible_python_interpreter: /usr/bin/python3

</pre>

### Testing Connection to nodes on Control Plane node
ansible all -m ping -u rosh

<pre>

node4 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
node3 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
node1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
node5 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
node2 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}

</pre>

# Install showmount on all Nodes
<pre> 
sudo apt-get update 
sudo apt-get install nfs-common 
</pre> 

# Create Non Root User on all Remote Servers
We will create user rosh on all servers 

## Create ansible play in file kube-cluster/initial.yml
<pre>
---
- hosts: all
  become: yes
  tasks:
    - name: create 'rosh' user
      user: name=rosh groups=sudo append=yes state=present createhome=yes shell=/bin/bash

    - name: allow 'rosh' to have passwordless sudo
      lineinfile:
        dest: /etc/sudoers
        line: 'rosh ALL=(ALL) NOPASSWD: ALL'
        validate: 'visudo -cf %s'

    - name: set up authorization key for 'rosh' user
      authorized_key: user=rosh key="{{item}}"
      with_file:
        - ~/.ssh/id_rsa.pub
</pre>

## Run Ansible playbook 
ansible-playbook -i /etc/ansible/hosts kube-cluster/initial.yml --ask-become-pass 
<pre>
BECOME password:

PLAY [all] *************************************************************************************************************************************************************************************

TASK [Gathering Facts] *************************************************************************************************************************************************************************
ok: [node4]
ok: [node5]
ok: [node3]
ok: [node1]
ok: [node2]

TASK [create 'rosh' user] **********************************************************************************************************************************************************************
ok: [node4]
ok: [node5]
ok: [node1]
ok: [node2]
ok: [node3]

TASK [allow 'rosh' to have passwordless sudo] **************************************************************************************************************************************************
ok: [node4]
ok: [node5]
ok: [node3]
ok: [node2]
ok: [node1]

TASK [set up authorization key for 'rosh' user] ************************************************************************************************************************************************
ok: [node5] => (item=ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCb7RBop8lZf0HCVQ/HBC6gdK0SeK3AGtJk4cdUEDXPKW7rSLx1Lv2u5yuC166OszJqzGgtsyKz8vbXrCYvXLhD5XfrANkI9JQjAG/qPNFiL65xu6AkbsOADD59Gz9+tGt5YDhRWRiU16CRa83TXKspR5vqhdVMTR+5n/AL0yDwomuRfpdMyHnw76lJuOAEpEKamGvu8RU5Qcb08hubGWUaiHFkhJLYW/Yjp8LEOhzK4AIvT1wwr5StyTCnQlSjOkna4zriOK37SCR3u4KPHXei0cNKTbkBgfXTt0TGAhRi7nW67euGCwiQhhkBZQxmhlciWT+kQFmQuFPkCr3Vf02FgCmEW2zt75goYPwSrkIgcyu5YrC1YEzan+U1G2aVVWZqGh2NyXy3sD45YtNz0pXt+TMTzKyWMfIgMT9Lpd4PsLeQlmgjLvnp6s6unk1XbLLpA5IDTBK8RHlNarL8bgP/+5SrzZ6qi9spd2U6TzuigtaHqAzqiROQ2PyXxCsOX+8= rosh@node1)
ok: [node4] => (item=ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCb7RBop8lZf0HCVQ/HBC6gdK0SeK3AGtJk4cdUEDXPKW7rSLx1Lv2u5yuC166OszJqzGgtsyKz8vbXrCYvXLhD5XfrANkI9JQjAG/qPNFiL65xu6AkbsOADD59Gz9+tGt5YDhRWRiU16CRa83TXKspR5vqhdVMTR+5n/AL0yDwomuRfpdMyHnw76lJuOAEpEKamGvu8RU5Qcb08hubGWUaiHFkhJLYW/Yjp8LEOhzK4AIvT1wwr5StyTCnQlSjOkna4zriOK37SCR3u4KPHXei0cNKTbkBgfXTt0TGAhRi7nW67euGCwiQhhkBZQxmhlciWT+kQFmQuFPkCr3Vf02FgCmEW2zt75goYPwSrkIgcyu5YrC1YEzan+U1G2aVVWZqGh2NyXy3sD45YtNz0pXt+TMTzKyWMfIgMT9Lpd4PsLeQlmgjLvnp6s6unk1XbLLpA5IDTBK8RHlNarL8bgP/+5SrzZ6qi9spd2U6TzuigtaHqAzqiROQ2PyXxCsOX+8= rosh@node1)
ok: [node1] => (item=ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCb7RBop8lZf0HCVQ/HBC6gdK0SeK3AGtJk4cdUEDXPKW7rSLx1Lv2u5yuC166OszJqzGgtsyKz8vbXrCYvXLhD5XfrANkI9JQjAG/qPNFiL65xu6AkbsOADD59Gz9+tGt5YDhRWRiU16CRa83TXKspR5vqhdVMTR+5n/AL0yDwomuRfpdMyHnw76lJuOAEpEKamGvu8RU5Qcb08hubGWUaiHFkhJLYW/Yjp8LEOhzK4AIvT1wwr5StyTCnQlSjOkna4zriOK37SCR3u4KPHXei0cNKTbkBgfXTt0TGAhRi7nW67euGCwiQhhkBZQxmhlciWT+kQFmQuFPkCr3Vf02FgCmEW2zt75goYPwSrkIgcyu5YrC1YEzan+U1G2aVVWZqGh2NyXy3sD45YtNz0pXt+TMTzKyWMfIgMT9Lpd4PsLeQlmgjLvnp6s6unk1XbLLpA5IDTBK8RHlNarL8bgP/+5SrzZ6qi9spd2U6TzuigtaHqAzqiROQ2PyXxCsOX+8= rosh@node1)
ok: [node3] => (item=ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCb7RBop8lZf0HCVQ/HBC6gdK0SeK3AGtJk4cdUEDXPKW7rSLx1Lv2u5yuC166OszJqzGgtsyKz8vbXrCYvXLhD5XfrANkI9JQjAG/qPNFiL65xu6AkbsOADD59Gz9+tGt5YDhRWRiU16CRa83TXKspR5vqhdVMTR+5n/AL0yDwomuRfpdMyHnw76lJuOAEpEKamGvu8RU5Qcb08hubGWUaiHFkhJLYW/Yjp8LEOhzK4AIvT1wwr5StyTCnQlSjOkna4zriOK37SCR3u4KPHXei0cNKTbkBgfXTt0TGAhRi7nW67euGCwiQhhkBZQxmhlciWT+kQFmQuFPkCr3Vf02FgCmEW2zt75goYPwSrkIgcyu5YrC1YEzan+U1G2aVVWZqGh2NyXy3sD45YtNz0pXt+TMTzKyWMfIgMT9Lpd4PsLeQlmgjLvnp6s6unk1XbLLpA5IDTBK8RHlNarL8bgP/+5SrzZ6qi9spd2U6TzuigtaHqAzqiROQ2PyXxCsOX+8= rosh@node1)
ok: [node2] => (item=ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCb7RBop8lZf0HCVQ/HBC6gdK0SeK3AGtJk4cdUEDXPKW7rSLx1Lv2u5yuC166OszJqzGgtsyKz8vbXrCYvXLhD5XfrANkI9JQjAG/qPNFiL65xu6AkbsOADD59Gz9+tGt5YDhRWRiU16CRa83TXKspR5vqhdVMTR+5n/AL0yDwomuRfpdMyHnw76lJuOAEpEKamGvu8RU5Qcb08hubGWUaiHFkhJLYW/Yjp8LEOhzK4AIvT1wwr5StyTCnQlSjOkna4zriOK37SCR3u4KPHXei0cNKTbkBgfXTt0TGAhRi7nW67euGCwiQhhkBZQxmhlciWT+kQFmQuFPkCr3Vf02FgCmEW2zt75goYPwSrkIgcyu5YrC1YEzan+U1G2aVVWZqGh2NyXy3sD45YtNz0pXt+TMTzKyWMfIgMT9Lpd4PsLeQlmgjLvnp6s6unk1XbLLpA5IDTBK8RHlNarL8bgP/+5SrzZ6qi9spd2U6TzuigtaHqAzqiROQ2PyXxCsOX+8= rosh@node1)

PLAY RECAP *************************************************************************************************************************************************************************************
node1                      : ok=4    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
node2                      : ok=4    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
node3                      : ok=4    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
node4                      : ok=4    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
node5                      : ok=4    changed=0    unreachable=0    failed=0    skipped=0    rescued=0    ignored=0
</pre>

# Installing Kubernetes dependencies 
Installs the following components 
Docker - Container runtime , its component that runs container 
kubeadm - a CLI tool that will install and configure various components of kubernetes cluster 
kubelet - Runs on all nodes and is a system service/program that handels node level operations 
kubectl - Its a commandline tool that issues commands to cluster using API Server 

## Setting up workspace directory & Ansible directory file 

### Create hosts file 
mkdir kube-cluster
vim /kube-cluster/hosts
<pre>
[masters]
master1 ansible_host=192.168.0.181 ansible_user=rosh
master2 ansible_host=192.168.0.182 ansible_user=rosh
master3 ansible_host=192.168.0.183 ansible_user=rosh


[worker]
worker1 ansible_host=192.168.0.184 ansible_user=rosh
worker2 ansible_host=192.168.0.185 ansible_user=rosh
</pre>
 
# References
<pre>
[building-a-raspberry-pi-kubernetes-cluster-on-ubuntu-20-04-using-kubeadm-and-containerd-as-the-runtime](https://pixelrobots.co.uk/2021/03/building-a-raspberry-pi-kubernetes-cluster-on-ubuntu-20-04-using-kubeadm-and-containerd-as-the-runtime/)

https://www.digitalocean.com/community/tutorials/how-to-create-a-kubernetes-cluster-using-kubeadm-on-ubuntu-20-04

https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ansible-on-ubuntu-20-04#step-1-%E2%80%94-installing-ansible
</pre>