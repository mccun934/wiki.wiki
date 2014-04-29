## Setup
On your controller host (where you execute commands from), ensure you have **EPEL** and do:

```
yum -y install ansible
rm /etc/ansible/hosts
alias ansible='ansible -k -u root -m shell all -a'
```
edit /etc/ansible/hosts to contain your list of hostnames you want to control, eg:

```
cat /etc/ansible/hosts
dhcp-8-30-226.lab.eng.rdu2.redhat.com
dhcp-8-30-195.lab.eng.rdu2.redhat.com
```

Edit /etc/ansible/ansible.cfg:

```
# uncomment this to disable SSH key host checking
host_key_checking = False
```


## Execute

`ansible "uptime"`