### Replication

* Using command -"/usr/local/bin/replica -n test -c -s <volume_size> -l <slab_size> -p <port> test replica creation for different names, volume sizes, slab sizes and ports. Use command - python /usr/local/rancher/cli/replica.py -a localhost -p 5000 status'.split() to verify the result. If there is error, read replica.<replica_name>.log

* create replica for a size less than total available size 
		Example: name = replica1, volume_size = 10G, slab_size = 1G, port = 5000

* create replica for size greater than total available size and verify it fails. An error message is expected here.
	Example: name = replica2, volume_size = 10G, slab_size = 1G, port = 5001

* create replica with same name as previously created and expect error message indicating same. New replica should not be created.

* create replica with volume_size that is not a multiple of 4K and expect failure with error.

* create replica with slab_size not a divisor of volume_size and expect failure with error.

* create replicas until disk is full and after disk is full, creation of new replica should fail with error.

* kill the replica daemon and list replica and expect it would fail. Start the replica daemon again and all the replica commands should work and repeat this few times with different replica options.

* create a new replica at same port as previously created and expect it would fail. 

* verify online: True/False stattus of the replica using “status” command of replica.py 

* verify capabilities of replica using “capabilities” command

* verify that “replication-status” command is giving the current status of replication task at given port

* using dump-volume -f <filename> dump entire replica to a file and using load-volume -f <filename>, load the volume with that contents of the file and expect successful dump & load

* changed-blocks - TBD later. Idea is to explore dd command and test it.

* snapshots - create ‘n’ number of snapshots for a replica using snap option

* list snapshots - list all the snapshots created for a replica using list-snapshots option 


### Controller 

* verify controller can be started at localhost at a given port using command - /usr/local/bin/controller -p 6000 -m 7000 -h localhost

* Create ‘n’ replicas across ‘n’ hosts. verify controller can be started and be connected to multiple hosts (Test with 3 hosts for now) and verify controller-status and replica status. Verify operations like snap, list-snapshot etc and verify everything is working

* verify controller can be started and be connected to 100 replicas in same host and verify controller-status and replica status. Verify operations like snap, list-snapshot etc and verify everything is working

* Stop/kill the controller and start again and verify it can connect to all the replicas again

* get controller status providing wrong port and verify replica daemon is not crashing
* python /usr/local/rancher/cli/replica.py -a localhost -p 7000 controller-status   

### Data Integrity
		
* This test cases Create three replicas - r1, r2, r3 and syncs the fourth replica from one of these replicas. Create three replicas and after adding few blocks to the volume, create 4th replica - r4. Now sync r4 to r1 using command - python /usr/local/rancher/cli/replica.py -a localhost -p 7000 connect localhost 5000. This will sync r4 listening at port 7000 to a replica listening at port 5000. 

* Verify sync worked with following steps:
dump-volume of r4 to a file r4dump, dump-volume of r1 to a file r1dump and get SHA1 of these files and verify they match
Get the generic hash of replicas r1 and r4 and verify they match (there is not API for this yet)

* create a snap s1. Add few more knows block data to volume using dd command. Take another snap s2. Diff s1 and s2 and verify it matches with the extra blocks added.
	

### Scalability

* Across 5 hosts, create 100s of replicas and verify daemon does not crash and able to list all these replicas and status is online

* Connect a controller to 100 replicas distributed across 5 different hosts and verify it is successful and controller daemon and none of the replicas crash