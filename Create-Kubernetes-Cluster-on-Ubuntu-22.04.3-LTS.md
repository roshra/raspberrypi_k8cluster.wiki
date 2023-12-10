# Environment 
* Three Control Plane Nodes
* Two Worker Nodes 

# OS on Nodes
<pre>
PRETTY_NAME="Ubuntu 22.04.3 LTS"
NAME="Ubuntu"
VERSION_ID="22.04"
VERSION="22.04.3 LTS (Jammy Jellyfish)"
VERSION_CODENAME=jammy
ID=ubuntu
ID_LIKE=debian
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
UBUNTU_CODENAME=jammy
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
Group Name = Servers has five nodes  
[all:vars]= subgroup ensures all hosts uses /usr/bin/python3  
Edit the file 
/etc/ansible/hosts
<pre>
[servers]
control1 ansible_host=192.168.0.181
control2 ansible_host=192.168.0.182
control3 ansible_host=192.168.0.183
worker1  ansible_host=192.168.0.184
worker2  ansible_host=192.168.0.185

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

## Check Ansible Inventory on Control Plane node
sudo ansible-inventory --list -y
<pre>
all:
  children:
    servers:
      hosts:
        control1:
          ansible_host: 192.168.0.181
          ansible_python_interpreter: /usr/bin/python3
        control2:
          ansible_host: 192.168.0.182
          ansible_python_interpreter: /usr/bin/python3
        control3:
          ansible_host: 192.168.0.183
          ansible_python_interpreter: /usr/bin/python3
        worker1:
          ansible_host: 192.168.0.184
          ansible_python_interpreter: /usr/bin/python3
        worker2:
          ansible_host: 192.168.0.185
          ansible_python_interpreter: /usr/bin/python3
</pre>

## Testing Connection to nodes on Control Plane node
ansible all -m ping -u rosh

<pre>
worker2 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
worker1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
control1 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
control2 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
control3 | SUCCESS => {
    "changed": false,
    "ping": "pong"
}
</pre>

# Disable Swap on all Nodes
`ansible all -a "sudo swapoff -a" -u rosh`

`ansible all -a "sudo sed -i '/ swap / s/^/#/' /etc/fstab" -u rosh`

# Create IPV4 bridge on all nodes

