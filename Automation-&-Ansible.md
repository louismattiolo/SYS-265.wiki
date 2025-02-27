# Introduction 
Ansible is an open-source automation tool used for configuration management, application deployment, and system administration. It operates agentlessly over SSH or WinRM, using YAML-based playbooks to define tasks. Its simplicity and scalability make it popular for managing servers and IT infrastructure efficiently.

This lab goal is to use an ansible system to setup automatic configurations/software deployments throughout the network. These are the computers we will be using

* controller (ubuntu) 10.0.5.90 controller01-louis
* ansible1 (centos) 10.0.5.91 ansible01-louis
* ansible2 (rocky) 10.0.5.92 ansible02-louis

***
# Setup

In order for Ansible to run properly we need to create some new privileged users

On controller, create a named sudo user `louis` and another called `deployer`

On ansible1 and ansible2, create a `sudo` user named `deployer` MAKE SURE ALL DEPLOYER PASSWORDS ARE THE SAME
`usermod -aG wheel username`  `usermod -aG adm/sudo username`

Make sure to add the DNS Forward and reverse lookup zones!

No need for domain joined


***

## Installing Ansible 


On controller01-louis type `sudo apt install ansible sshpass python3-paramiko`

Then run `ansible --version` to verify the installion.

## Passwordless Login

* Create the directory and file /etc/sudoers.d/sys265 on all Linux systems.
* Add the following line
![image](https://github.com/user-attachments/assets/e5334354-e318-461b-8f3b-5f8e220001e4)


On controller01 we need to create an RSA keypair with a passphrase private key. Then we need to use ssh-copy-id, add the controller01 public key to the deployer accounts on ansible01 and 02

* On controller01 run `ssh-keygen`
* Copy the key over using `ssh-copy-id -i ~/.ssh/id_rsa.pub deployer@hostname`
* Run `eval $(ssh-agent)` to start the ssh agent
* Run `ssh-add -t 14400` to increase the time before needing to authenticate again. (14400 = 4 hours)

Now you should be able to ssh without the need for a password. 

Troubleshooting: MAKE SURE PORT 22 IS ALLOWED, MAKE SURE THE SSHD SERVICE IS RUNNING `Get-Service sshd` `Start-Service sshd` `Restart-Service sshd`


***

Now that Ansible is installed we need to setup the directory hierarchy and inventory file on controller01.  Make sure you are in the `/home/deployer` directory. 

Here is the commands to create such
```
mkdir -p ansible/roles
cd ansible/
echo ansible01-louis>> inventory.txt
echo ansible02-louis>> inventory.txt
cat inventory.txt
ansible all -m ping -i inventory.txt
```

Should result in something like this. 
![image](https://github.com/user-attachments/assets/bc4cf05e-eb92-400d-8777-51a79a439368)

***


**Write up work in progress**



