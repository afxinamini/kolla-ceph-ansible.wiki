# Welcome to the kolla-ceph-ansible wiki!
## Big Picture:

![Deployment Diagram](https://cloud.terabit.club/DeploymentDiagram.png)

## Lab Environment:
1. Physical Server as Ansible Host:
   - CPU:         Intel(R) Xeon(R) CPU E5-2650L v2 @ 1.70GHz (40 core)
   - RAM:         128 GB
   - Disk:        Single SSD 550 GB (system OS)

2. VM1: as Openstack Controller Node
   - CPU:         8 vCore
   - RAM:         32 GB
   - Disk:
     - 50 GB (OS):
       - Partition  /      10GB
       - Partition  /var   40GB
     - 3 x 20 GB Ceph OSD
   - Networks:
     - Ceph Public(enp2s0):     10.20.30.2/24
     - Ceph Cluster(enp3s0):    10.20.31.2/24
     - Management(enp4s0):      10.20.32.2/24
     - External(enp5s0):        10.20.33.2/24

3. VM2: as Openstack Compute Node 1
   - CPU:         8 vCore
   - RAM:         32 GB
   - Disk:
     - 50 GB (OS):
       - Partition  /      10GB
       - Partition  /var   40GB
     - 3 x 20 GB Ceph OSD
   - Networks:
     - Ceph Public(enp2s0):     10.20.30.3/24
     - Ceph Cluster(enp3s0):    10.20.31.3/24
     - Management(enp4s0):      10.20.32.3/24
     - External(enp5s0):        10.20.33.3/24

4. VM3: as Openstack Compute Node 2
   - CPU:         8 vCore
   - RAM:         32 GB
   - Disk:
     - 50 GB (OS):
       - Partition  /      10GB
       - Partition  /var   40GB
     - 3 x 20 GB Ceph OSD
   - Networks:
     - Ceph Public(enp2s0):     10.20.30.4/24
     - Ceph Cluster(enp3s0):    10.20.31.4/24
     - Management(enp4s0):      10.20.32.4/24
     - External(enp5s0):        10.20.33.4/24
---------------------------------------------------------------------
# Deployment Steps:
## Step 1: Deploy Ceph Cluster ([Reference](https://docs.ceph.com/projects/ceph-ansible/en/latest/index.html))
### On The Ansible Host
- create a directory for whole ceph and kolla deployment  
```
mkdir ceph-kolla-ansible
cd ceph-kolla-ansible
```  
  
- create virtual env:  
```
python3 -m venv venv
source venv/bin/activate
```
  
- clone ceph-ansible repo:  
```
git clone https://github.com/ceph/ceph-ansible.git
cd ceph-ansible
```  
  
- as we are going to use branch stable-6.0:  
`git checkout stable-6.0`  
  
- install ceph ansible requirements:  
`pip install -r requirements.txt`  
  
- create a hosts file  
`nano hosts`  
you can use [hosts file](https://github.com/afxinamini/kolla-ceph-ansible/blob/master/ceph-ansible/hosts) as an example.  
  
- create all.yml deployment variable:  
ceph-ansible have a well in-file documentation and you can use its samples to configure variables.  
```
cp group_vars/all.yml.sample group_vars/all.yml
nano group_vars/all.yml
```  
or you can use [all.yml](https://github.com/afxinamini/kolla-ceph-ansible/blob/master/ceph-ansible/group_vars/all.yml) as an example and edit it directly.  
`nano group_vars/all.yml`  
  
- for more granule configuration edit specific sample files:  
in our case we edit the osds.yaml to specify osd disks.  
`nano group_vars/osds.yml`  
you can use [osds.yml](https://github.com/afxinamini/kolla-ceph-ansible/blob/master/ceph-ansible/group_vars/osds.yml) as an example.  
  
- create playbook:  
you can use ceph-ansible site.yml.sample  
`mv site.yml.sample site.yml`  
or  
`nano site.yml`  
and then copy [site.yml](https://github.com/afxinamini/kolla-ceph-ansible/blob/master/ceph-ansible/site.yml) in it.  
  
- test conectivity:  
`ansible -i hosts -m ping all`  
  
- deploy ceph cluster:  
`ansible-playbook -i hosts site.yml`  

if mons failed on quorum ensure that each node can reach each other by their hostnames edit /etc/hosts on every node:  
`nano /etc/hosts`  

Ref: https://docs.ceph.com/projects/ceph-ansible/en/latest/index.html 

## Step 2: Deploy Kolla Ansible ([Reference](https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html)):
- Install dependencies:  
```
sudo apt update  
sudo apt install python3-dev libffi-dev gcc libssl-dev
source venv/bin/activate
pip install 'ansible<3.0'
```  
  
- Install Kolla-ansible:
```
pip install kolla-ansible
```  
- Prepare Kolla Environment:
```
sudo mkdir -p /etc/kolla
sudo chown $USER:$USER /etc/kolla

cp -r venv/share/kolla-ansible/etc_examples/kolla/* /etc/kolla
cp /venv/share/kolla-ansible/ansible/inventory/* .
```   
  
- Prepare Inventory File:  
as we are deploying openstack on a multiple node environment, we can use just copied inventory file or use [multinode](https://github.com/afxinamini/kolla-ceph-ansible/blob/master/kolla/multinode).  
  
- Check Connectivity:
`ansible -i multinode all -m ping`  
  
- Generate Openstack Services Passwords:  
`kolla-genpwd`  
this command will generate a passwords file in `/etc/kolla/passwords.yml`  
after passwords generation you can edit this file for custom password, for example Horizon admin login.  
  
- Edit Openstack Deployment Configs:  
kolla-ansible provides a well in-file document and options for `/etc/kolla/globals.yml`.  
you can edit the file or use [globals,yml](https://github.com/afxinamini/kolla-ceph-ansible/blob/master/etc/kolla/globals.yml) as our kolla deployment config file.  
`nano /etc/kolla/globals.yml`

- Copy Ceph Config file and Keyrings:  
since kolla-ansible does not install Ceph directly and uses an external Ceph deployment,  
we should integrate it with our existing Ceph backend:  
```
mkdir -p /etc/kolla/config/{cinder,glance,nova}
mkdir -p /etc/kolla/config/cinder/{cinder-backup,cinder-volume}
```  
follow this reference in order to copy ceph.conf and Openstack keyrings from existing Ceph files for wanted services:  
[external-ceph-guide.html](https://docs.openstack.org/kolla-ansible/latest/reference/storage/external-ceph-guide.html)  
  
- Deploy Openstack Services:  
```
kolla-ansible -i ./multinode bootstrap-servers
kolla-ansible -i ./multinode prechecks
kolla-ansible -i ./multinode deploy
```  
  
### Using OpenStack:  
1. install openstack cli:  
```
pip install python3-openstackclient
```  
2. OpenStack requires an openrc file where credentials for admin user are set. To generate this file:  
```
kolla-ansible post-deploy
. /etc/kolla/admin-openrc.sh
```  
3. There is a script that will create example networks, images, and so on.  
```
venv/share/kolla-ansible/init-runonce
```