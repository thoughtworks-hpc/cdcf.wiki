# Yanghui Cluster testing environment manual

The manual is divided into 2 sections:

* 'Run and Analyze Yanghui Cluster App' section is for people who want to use the application.

* 'Setup Yanghui Cluster environment' section is for people who want to set up the environment for the application to run.

## Run and Analyze Yanghui Cluster App

### Deploy and run Yanghui Cluster App by Github trigger

We use Github to manually trigger the automatic deployment and running of Yanghui Cluster App.

Github requires personal access token to trigger the workflow:

https://docs.github.com/en/github/authenticating-to-github/creating-a-personal-access-token

After getting the personal access token:

```
$ git clone https://github.com/thoughtworks-hpc/cdcf.git
$ sh cdcf/deployment/trigger_github_deploy_workflow.sh {username:personal_access_token}
```

You can check the status of the 'Publish, deploy and run Docker image' workflow from [Github Actions](https://github.com/thoughtworks-hpc/cdcf/actions).

### Deploy and run Yanghui Cluster App automatically

Yanghui Cluster App can be triggered automatically by certain Github event, for example,  you can change the [workflow_dispatch] which is currently used by Github trigger to [[push]](https://docs.github.com/en/actions/reference/events-that-trigger-workflows) in cdcf/.github/workflows/publish_and_deploy_image.yml:

```yaml
name: 'Publish, deploy and run Docker image'
on: [workflow_dispatch]
```

### Deploy and run Yanghui Cluster App manually

You can also deploy and run Yanghui Cluster App without Github trigger by running the script: 

```shell
$ git clone https://github.com/thoughtworks-hpc/cdcf.git
$ sh cdcf/deployment/start_yanghui_cluster.sh
```

There's also a script 'stop_yanghui_cluster.sh' to stop the Yanghui Cluster App in the same folder.

### Analyse Yanghui Cluster App log

Visit Kibana webpage:

```
http://{elk_node_ip}:5601
```

Logs are collected by elastic search using the index of 'cdcf_log'. You should create an index pattern in Kibana Stack Management in order to see all the logs in the Yanghui Cluster:

https://www.elastic.co/guide/en/kibana/current/index-patterns.html

After the index pattern is created, you can go to Kibana Discover to check out all the logs of Yanghui Cluster.

## Setup Yanghui Cluster environment

### Ansible setup

#### Connecting to remote nodes
Ansible communicates with remote machines over the SSH protocol. By default, Ansible uses native OpenSSH and connects to remote machines using your current user name, just as SSH does.

Following is the method we tried, but not recommended, because it is not secure.

```shell
// Generate ssh key
$ ssh-keygen

// Make sure current user has password configured
$ sudo passwd {your_username}

// Change PasswordAuthentication in the following file from no to yes
$ sudo vim /etc/ssh/sshd_config

$ service sshd restart

// Modify /etc/ansible/hosts
$ sudo vim /etc/ansible/hosts
[all:vars]
ansible_connection=ssh
ansible_user={your_username}
ansible_ssh_pass={your_password}

// Modify ansible.cfg, uncomment 'hostkey checking false'
$ sudo vim /etc/ansible/ansible.cfg
hostkey checking false
```

#### Ansible Installation

Install ansible under Ubuntu:

```   shell
$ sudo apt update
$ sudo apt install software-properties-common
$ sudo apt-add-repository --yes --update ppa:ansible/ansible
$ sudo apt install ansible
```

### Close firewall

Close firewall under Ubuntu:

```
sudo ufw disable
```

### Cluster setup

#### Configure ansible inventory

In Yanghui Cluster, there are 3 kinds of nodes: client, server and worker. These nodes should all be configured in the ansible inventory file(default location: /etc/ansible/hosts):

Here is an example:

```ini
[client]
172.30.28.2 client=172.30.28.2 server=172.30.28.19

[server]
172.30.28.19 server=172.30.28.19

[worker]
172.30.28.20 server=172.30.28.19 worker=172.30.28.20
172.30.28.5 server=172.30.28.19 worker=172.30.28.5
172.30.28.28 server=172.30.28.19 worker=172.30.28.28
```

Specify each node's ip address:

```ini
[client]
172.30.28.2
```

For client, you should also define ansible inventory variables of client itself and server:

```ini
[client]
172.30.28.2 client=172.30.28.2 server=172.30.28.19
```

For server, you should also define ansible inventory variables of server itself:

```ini
[server]
172.30.28.19 server=172.30.28.19
```

For worker, you should also define ansible inventory variables of worker itself and server:

```ini
[worker]
172.30.28.20 worker=172.30.28.20 server=172.30.28.19 
```

#### Check cluster connections

Use the ansible ping module to ping all the nodes in your inventory:

```shell
$ ansible all -m ping
```

### Docker Install

Install docker on all nodes in inventory:

```shell
$ git clone https://github.com/thoughtworks-hpc/cdcf.git
$ sh cdcf/deployment/install_docker.sh
```

> In order for managing docker as a non-root user capability in the script to take effect, you should log out and log in from terminal.

### ELK

In our project, ELK(elastic search, log stash and kibana) runs on a single node in the cluster while filebeat runs on all the other nodes to collect logs and send back to ELK.

#### Configure ELK node in ansible inventory

The ELK node should be configured in the ansible inventory file(default location: /etc/ansible/hosts):

Here is an example:

```ini
[elk]
172.30.28.6
```

#### Start ELK

You should first go to ELK node and then start ELK:

```shell
$ git clone https://github.com/thoughtworks-hpc/cdcf.git
$ sh cdcf/deployment/start_elk.sh
```

There's also a script 'stop_elk.sh' to stop ELK in the same folder.

#### Deploy and start filebeat

Configure filebeat:

Inside cdcf/deployment/ansible_playbook/filebeat_config.yml, change the placeholder to your actual elk node ip address:

```yaml
setup.kibana:
  host: "{elk_node_ip_address}:5601"
output.logstash:
  hosts: ["{elk_node_ip_address}:5044"]
```

Deploy filebeat to all nodes in the Yanghui Cluster to collect logs generated in /tmp/log/:

```shell
$ git clone https://github.com/thoughtworks-hpc/cdcf.git
$ sh cdcf/deployment/start_filebeat.sh
```

There's also a script 'stop_filebeat.sh' to stop filebeat in the same folder.

### Github self-hosted runner setup

In order for Github to deploy and run Yanghui Cluster App to the Yanghui Cluster you just setup automatically, you should install a Github self-hosted runner on the node which has ansible inventory configured.

Follow the directions in the URL:

https://github.com/thoughtworks-hpc/cdcf/settings/actions/add-new-runner

After setup, remember to refer to the newly installed self-hosted runner in the workflow of cdcf/.github/workflows/publish_and_deploy_image.yml.