# Nocturne Miner Anisible

This is a simple Ansible playbook to deploy the Nocturne Miner on a set of servers.

This will auto setup the config so 0 setup is required!!

A couple commands and you can deploy on 10s or 100s of servers.


# Installing Ansible

## Ubuntu
```
sudo apt update
sudo apt install software-properties-common
sudo add-apt-repository --yes --update ppa:ansible/ansible
sudo apt install ansible
```

For more information, see the [Ansible documentation](https://docs.ansible.com/ansible/latest/installation_guide/installation_distros.html).

# Usage

Create a hosts.ini file with the servers you want to deploy the Nocturne Miner to.

Should look like this:

```
[midnight_miners]
ip1
ip2
...
```


Download and Run the miners with:
```
ansible-playbook -i hosts.ini -u root --key-file ./path/to/ssh_key.ppk --ssh-common-args='-o StrictHostKeyChecking=accept-new -o BatchMode=yes' site.yml
```

Save the settings with:
```
ansible-playbook -i hosts.ini -u root --key-file ./path/to/ssh_key.ppk --ssh-common-args='-o StrictHostKeyChecking=accept-new -o BatchMode=yes'  fetch-settings.yml
```

Save the logs with:
```
ansible-playbook -i hosts.ini -u root --key-file ./path/to/ssh_key.ppk --ssh-common-args='-o StrictHostKeyChecking=accept-new -o BatchMode=yes' fetch-logs.yml
```