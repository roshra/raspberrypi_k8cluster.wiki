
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

## Copy SSH keys to all nodes
<pre>
node1
ssh-copy-id [rosh@192.168.0.181](mailto:rosh@192.168.0.181)
ssh-copy-id [rosh@192.168.0.182](mailto:rosh@192.168.0.182)
ssh-copy-id [rosh@192.168.0.183](mailto:rosh@192.168.0.183)
node2
ssh-copy-id [rosh@192.168.0.180](mailto:rosh@192.168.0.180)
ssh-copy-id [rosh@192.168.0.182](mailto:rosh@192.168.0.182)
ssh-copy-id [rosh@192.168.0.183](mailto:rosh@192.168.0.183)

node3
ssh-copy-id [rosh@192.168.0.180](mailto:rosh@192.168.0.180)
ssh-copy-id [rosh@192.168.0.181](mailto:rosh@192.168.0.181)
ssh-copy-id [rosh@192.168.0.183](mailto:rosh@192.168.0.183)
 node4
ssh-copy-id [rosh@192.168.0.180](mailto:rosh@192.168.0.180)
ssh-copy-id [rosh@192.168.0.181](mailto:rosh@192.168.0.181)
ssh-copy-id [rosh@192.168.0.182](mailto:rosh@192.168.0.182)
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
cat /etc/ansible/hosts
[server]
192.168.0.181
192.168.0.182
192.168.0.183 [all:vars]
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
rosh@node1:~$ sudo ansible-inventory --list -y
<pre>
all:
  children:
    server:
      hosts:
        192.168.0.181:
          ansible_python_interpreter: /usr/bin/python3
        192.168.0.182:
          ansible_python_interpreter: /usr/bin/python3
        192.168.0.183:
          ansible_python_interpreter: /usr/bin/python3
</pre>

### Testing Connection to nodes on Control Plane node
<pre>

192.168.0.183 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
192.168.0.181 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
192.168.0.182 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
</pre>

# Install showmount on all Nodes
<pre> 
sudo apt-get update 
sudo apt-get install nfs-common 
</pre> 

# References
<pre>
[building-a-raspberry-pi-kubernetes-cluster-on-ubuntu-20-04-using-kubeadm-and-containerd-as-the-runtime](https://pixelrobots.co.uk/2021/03/building-a-raspberry-pi-kubernetes-cluster-on-ubuntu-20-04-using-kubeadm-and-containerd-as-the-runtime/)

https://www.digitalocean.com/community/tutorials/how-to-create-a-kubernetes-cluster-using-kubeadm-on-ubuntu-20-04

https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-ansible-on-ubuntu-20-04#step-1-%E2%80%94-installing-ansible
</pre>