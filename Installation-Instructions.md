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
  
Since Kolla Ansible does not provide support for provisioning and configuring a Ceph cluster directly,  
we should use a tool dedicated to this purpose, such as:  
- ceph-ansible  
- cephadm  
  
in this scenario we are going to use ceph-ansible and deploy its services directly on VMs (without containerization)  
  
## Step 1: Environment Preparation  
**Since we are working with ansible following section commands runs on Ansible Host (bare metal server)**
### Create a directory for whole ceph and kolla deployments:  
```
mkdir ceph-kolla-ansible
cd ceph-kolla-ansible
```  

### Create virtual env:  
```
python3 -m venv venv
source venv/bin/activate
```  
    
## Step 2: Deploy Ceph Cluster ([Reference](https://docs.ceph.com/projects/ceph-ansible/en/latest/index.html))  
  
### Clone ceph-ansible repo:  
```
git clone https://github.com/ceph/ceph-ansible.git
cd ceph-ansible
```  
  
### Select ceph branch:  
as we are going to use branch stable-6.0:  
```
git checkout stable-6.0
```  
  
### Install ceph ansible requirements:  
```
pip install -r requirements.txt
```  
  
### Create a hosts file:  
```
nano hosts
```  
you can use [hosts file](https://github.com/afxinamini/kolla-ceph-ansible/blob/master/ceph-ansible/hosts) as an example.  
  
### Create all.yml deployment variable:  
ceph-ansible have a well in-file documentation and you can use its samples to configure variables.  
```
cp group_vars/all.yml.sample group_vars/all.yml
nano group_vars/all.yml
```  
or you can use [all.yml](https://github.com/afxinamini/kolla-ceph-ansible/blob/master/ceph-ansible/group_vars/all.yml) as an example and edit it directly.  
```
nano group_vars/all.yml
```  
  
### For more granule configuration edit specific sample files:  
in our case we edit the osds.yaml to specify osd disks.  
```
nano group_vars/osds.yml
```  
you can use [osds.yml](https://github.com/afxinamini/kolla-ceph-ansible/blob/master/ceph-ansible/group_vars/osds.yml) as an example.  
  
### Create playbook:  
you can use ceph-ansible site.yml.sample  
```
mv site.yml.sample site.yml
```  
or  
```
nano site.yml
```  
and then copy [site.yml](https://github.com/afxinamini/kolla-ceph-ansible/blob/master/ceph-ansible/site.yml) in it.  
  
### Test conectivity:  
```
ansible -i hosts -m ping all
```  
  
### Deploy ceph cluster:  
```
ansible-playbook -i hosts site.yml
```  

If mons failed on quorum ensure that each node can reach each other by their hostnames,  
edit /etc/hosts on every node and add IP Hostname properly:  
```
nano /etc/hosts
```  
---------------------------------------------------------------------
## Step 2: Deploy Kolla Ansible ([Reference](https://docs.openstack.org/kolla-ansible/latest/user/quickstart.html)):  
### Install Dependencies:  
```
sudo apt update  
sudo apt install python3-dev libffi-dev gcc libssl-dev
```
since we are working with virtual environment:  
```
source venv/bin/activate
pip install 'ansible<3.0'
```  
  
### Install Kolla-ansible:
1. Install kolla-ansible and its dependencies using pip.
```
pip install kolla-ansible
```  
2. Create the /etc/kolla directory:  
```
sudo mkdir -p /etc/kolla
sudo chown $USER:$USER /etc/kolla
```
3. Copy globals.yml and passwords.yml to /etc/kolla directory:  
```
cp -r venv/share/kolla-ansible/etc_examples/kolla/* /etc/kolla
```   
4. Copy all-in-one and multinode inventory files to the current directory.  
```
cp venv/share/kolla-ansible/ansible/inventory/* .
```
### Prepare Inventory File:  
1. since we are deploying Openstack on a multi-node environment, we can use just copied inventory file or use [multinode](https://github.com/afxinamini/kolla-ceph-ansible/blob/master/kolla/multinode).  
  
2. Check whether the configuration of inventory is correct or not, run::
```
ansible -i multinode all -m ping
```  
  
### Generate Openstack Services Passwords:  
Passwords used in our deployment are stored in `/etc/kolla/passwords.yml` file. All passwords are blank in this file and have to be filled either manually or by running random password generator:
```
kolla-genpwd
```  
after passwords generated you can edit this file for custom passwords, for example edit Horizon admin login.  
  
### Edit Openstack Deployment Configs:  
`globals.yml` is the main configuration file for Kolla Ansible. There are a few options that are required to deploy Kolla Ansible.  
all options and configurations are well in-file documented and can be choose easily.  
you can edit the file or use [globals,yml](https://github.com/afxinamini/kolla-ceph-ansible/blob/master/etc/kolla/globals.yml) as our kolla deployment config file.  
```
nano /etc/kolla/globals.yml
```

### Copy Ceph Config file and Keyrings ([Reference](https://docs.openstack.org/kolla-ansible/latest/reference/storage/external-ceph-guide.html)):  
Kolla Ansible does not provide support for provisioning and configuring a Ceph cluster directly.  
Instead we should use our existing deployed Ceph.  
Ceph storage pools and credentials are deployed in previous section, which is required by Kolla Ansible.  
  
1. Login in Controller node (VM1) and cat ceph.conf and keyrings files:
```
ssh user@controller-node
sudo cat /etc/ceph/ceph.conf
sudo cat /etc/ceph/ceph.client.{cinder,glance,cinder-backup}.keyring
```  
  
2. create config directories:  
```
mkdir -p /etc/kolla/config/{cinder,glance,nova}
mkdir -p /etc/kolla/config/cinder/{cinder-backup,cinder-volume}
```  
  
3. copy ceph.conf file contents to Ansible Host /etc/kolla/ paths.  
use [ceph.conf](https://github.com/afxinamini/kolla-ceph-ansible/blob/master/etc/kolla/config/glance/ceph.conf) as the template. you can do so by creating a temp file and then copy it to multiple paths:  
```
nano ./ceph.conf
cp ceph.conf /etc/kolla/config/cinder/
cp ceph.conf /etc/kolla/config/glance/
cp ceph.conf /etc/kolla/config/nova/
```  
  
4. copy corresponding service keyrings to correct paths:  
- copy contents of `/etc/ceph/ceph.client.cinder.keyring` from controller node  
and paste it to:  
`/etc/kolla/config/cinder/ceph.client.cinder.keyring`,  
`/etc/kolla/config/cinder/cinder-backup/ceph.client.cinder.keyring`,  
`/etc/kolla/config/cinder/cinder-volume/ceph.client.cinder.keyring`, and  
`/etc/kolla/config/nova/ceph.client.cinder.keyring`  
on Ansible Host  
- copy contents of `/etc/ceph/ceph.client.cinder-backup.keyring` from controller node  
and paste it to:  
`/etc/kolla/config/cinder/cinder-backup/ceph.client.cinder-backup.keyring` on Ansible Host  
- copy contents of `/etc/ceph/ceph.client.glance.keyring` from controller node  
and paste it to:  
`/etc/kolla/config/glance/ceph.client.glance.keyring` on Ansible Host  
  
### Deploy Openstack Services:  
1. Bootstrap servers with kolla deploy dependencies:  
```
kolla-ansible -i ./multinode bootstrap-servers
```
2. Do pre-deployment checks for hosts:  
```
kolla-ansible -i ./multinode prechecks
```
3. Finally proceed to actual OpenStack deployment:
```
kolla-ansible -i ./multinode deploy
```  
When this playbook finishes, OpenStack should be up, running and functional!  
  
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