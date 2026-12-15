# ansible-ec2-setupAnsible Setup on AWS EC2

Hands-on lab: a control node managing two target nodes with Ansible on AWS EC2 (Amazon Linux 2023, ap-south-2). Commands were run in MobaXterm, with screenshots of each step.

Architecture
1 control node (Ansible installed)
2 target nodes (managed over SSH)
User ansadmin with passwordless sudo on all 3 servers
Steps
1. Log in to all 3 servers as ansadmin

useradd, passwd, a sudoers rule, and password authentication enabled in sshd_config.

Login

2. Generate an SSH key on the control node

ssh-keygen -t rsa -N "" -f ~/.ssh/id_rsa

ssh-keygen

3. Install Ansible on the control node

sudo dnf install -y python3-pip and sudo pip3 install ansible

Ansible install

4. Copy the public key to the target nodes

ssh-copy-id ansadmin@<node-private-ip>

Node 1

Node 2

5. Create the inventory and test connectivity

ansible all -i inventory -m ping

Ping

6. Add ansible.cfg

Sets the inventory path, the Python interpreter, and host key checking, so -i is no longer needed.

ansible.cfg

7. Run ad-hoc commands on all nodes

ansible all -a "hostname", ansible all -a "uptime", ansible all -a "df -h /"

Ad-hoc commands

Result

The control node reaches both target nodes over key-based SSH, and one command runs on every node at once.
