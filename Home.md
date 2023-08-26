
![ohm](https://github.com/roshra/raspberrypi_k8cluster/assets/18592929/437026fe-de71-4693-88fd-d1ba7255cad2)

# Welcome to the raspberrypi_k8cluster wiki!
Welcome to my page where i am building my own Raspberry Pi Cluster for Fun and learning 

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

# SSH into Ubuntu version 23.04
*sudo apt update 
*sudo apt install openssh-server
*systemctl status ssh
`○ ssh.service - OpenBSD Secure Shell server`
     `Loaded: loaded (/lib/systemd/system/ssh.service; disabled; preset: enabled)`
    `Drop-In: /etc/systemd/system/ssh.service.d`
             `└─00-socket.conf`
     `Active: inactive (dead)`
`TriggeredBy: ● ssh.socket`
       `Docs: man:sshd(8)`
             `man:sshd_config(5)`
* sudo systemctl start ssh
* sudo systemctl enable ssh
`Synchronizing state of ssh.service with SysV service script with /lib/systemd/systemd-sysv-install.`
`Executing: /lib/systemd/systemd-sysv-install enable ssh`
`Created symlink /etc/systemd/system/sshd.service → /lib/systemd/system/ssh.service.`
`Created symlink /etc/systemd/system/multi-user.target.wants/ssh.service → /lib/systemd/system/ssh.service.`
* sudo systemctl status ssh
> `ssh.service - OpenBSD Secure Shell server`
>      `Loaded: loaded (/lib/systemd/system/ssh.service; enabled; preset: enabled)`
>     `Drop-In: /etc/systemd/system/ssh.service.d`
>              `└─00-socket.conf`
>      `Active: active (running) since Sun 2023-08-27 00:30:23 IST; 42s ago`
> `TriggeredBy: ● ssh.socket`
>        `Docs: man:sshd(8)`
>              `man:sshd_config(5)`
>    `Main PID: 4196 (sshd)`
>       `Tasks: 1 (limit: 8716)`
>         `CPU: 96ms`
>      `CGroup: /system.slice/ssh.service`
>              `└─4196 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"`

> `Aug 27 00:30:23 node1 systemd[1]: Starting ssh.service - OpenBSD Secure Shell server...`
> `Aug 27 00:30:23 node1 sshd[4196]: Server listening on :: port 22.`
> `Aug 27 00:30:23 node1 systemd[1]: Started ssh.service - OpenBSD Secure Shell server.`

