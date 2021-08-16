# Welcome to the kolla-ceph-ansible wiki!
## Big Picture:

![Deployment Diagram](https://cloud.terabit.club/DeploymentDiagram.png)

## Lab Environment:
1. physical server with:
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


