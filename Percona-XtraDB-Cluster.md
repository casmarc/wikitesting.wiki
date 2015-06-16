|Severity|Name|
|-----    |-----|
|NA-Info | Local state changed to - Joining a cluster | 
|NA-Info | Local state changed to - node donor/desynced | 
|NA-Warning | CDO: MySQL Galera - 2: pt-table-checksum differences found | 
|Warning | [System: Recently Rebooted](#recently-rebooted) |
|Warning | [InnoDB uncheckpointed bytes in the last 10m > ###MB on](#innodb-uncheckpointed-bytes-in-the-last-10m--mb-on) | 
|Warning | [More than 500 threads on](#more-than-500-threads-on) | 
|Warning | [Replication conflicts - Wsrep_local_bf_aborts](#replication-conflicts---wsrep_local_bf_aborts) | 
|Warning | [Thread in state Copying_to_tmp_table for more than 6min on {HOSTNAME}](thread-in-state-copying_to_tmp_table-for-more-than-6min-on-hostname) | 
|Warning | [Replication conflicts - Wsrep_local_cert_failures](#replication-conflicts---wsrep_local_cert_failures) | 
|Warning | [Server {HOSTNAME} is waiting on table locks](#server-hostname-is-waiting-on-table-locks) | 
|Warning | [Load Average > ##](#load-average-)  | 
|Warning | [Memory Free < ##](#memory-free-)  | 
|Warning | [Swap Space Free < ##](#swap-Space-Free-) | 
|Warning | [Disk Space: /data < ##](#disk-space-data-) | 
|Warning | [Cluster flow control paused over 50% of the time](#cluster-flow-control-paused-over-50-of-the-time) | 
|Critical | [Cluster Node not functional](#cluster-node-not-functional) | 
|Critical | [Not connected to the cluster](#not-connected-to-the-cluster) | 
|Critical | [System: Load Average > ##](#system-load-average-) | 
|Critical | [System: Swap Space Free < ##](#system-swap-space-free-) | 
|Critical | [Disk Space: #{DISK} <](#disk-space-disk-) | 
|Host Down | [Host Unresponsive](#host-unresponsive) | 
|Host Down | Process mysqld not running on {HOSTNAME} | 
|Host Down | Zabbix: Agent Unresponsive | 

#Informational

###Local state changed to - node donor/desynced
No action is needed. This message indicates a backup is in process or the node is syncing another member.
###Local state changed to - Joining a cluster
The node had temporarily disconnected or restarted and now is in the processes of joining the cluster. If this message persists for over 10 minutes then there is more then likely a [SST](#sst---state-snapshot-transfer--) state transfer in progress.

#Warning
### Recently Rebooted
In most cases a server restart for cloud deployments will fail to boot because of raid and encryption on /data drive. Depending on the shutdown, the node could have also unregistered from chef. 

###InnoDB uncheckpointed bytes in the last 10m > ###MB on
This alert indicates a busy system is causing MySQL to not write its history back to disk. There is no way to resolve this warning, so other than a ticket no action is needed. 

###More than 500 threads on
More of an informative alert, then an indicator of an issue. There is no resolution or action to be taken if this alert is raised without any other alerts. It can be an artifact of how connections are made and held to the database as well as a busy system. 

###Replication conflicts - Wsrep_local_bf_aborts
This alert indicates there is a [multi-node writing](#multi-node-writing) situation. At the moment there is no easy way to stop multi-node writing. Here is a very brute force method and should only be done is cases where multi-node writing is causing the cluster to lock up or other high level failures.

 [Understanding multi-node writing conflicts](https://www.percona.com/blog/2012/11/20/understanding-multi-node-writing-conflict-metrics-in-percona-xtradb-cluster-and-galera/)
"To be clearer: a transaction was open on this node (not-yet-committed), and a conflicting writeset from some other node that was being applied caused a locking conflict.  Again, first committed (from some other node) wins, so our open transaction is again rolled back.  “bf” stands for brute-force:  any transaction can get aborted by galera any time it is necessary."

STEPS: [Stop multi-node writing gracefully](#stop-multi-node-writing-gracefully)
	 
	
###Thread in state Copying_to_tmp_table for more than 6min on {HOSTNAME}
No action can or should be taken. 

###Replication conflicts - Wsrep_local_cert_failures
This alert indicates there is a [multi-node writing](#multi-node-writing) situation. At the moment there is no easy way to stop multi-node writing. Here is a very brute force method and should only be done is cases where multi-node writing is causing the cluster to lock up or other high level failures.

 [Understanding multi-node writing conflicts](https://www.percona.com/blog/2012/11/20/understanding-multi-node-writing-conflict-metrics-in-percona-xtradb-cluster-and-galera/)
"To put it another way, some other conflicting write from some other node was committed before we could commit, and so we must abort."

STEPS: [Stop multi-node writing gracefully](#stop-multi-node-writing-gracefully)

###Server {HOSTNAME} is waiting on table locks
No actions can be or should be taken. Monitor situation, as extended table locks will eventually cause issues. 

###Load Average >
No actions can be taken. See Defect [DE1175](https://rally1.rallydev.com/#/26148394249d/detail/defect/34720562832)

###Memory Free <
No actions can be taken.

###Swap Space Free <
No actions can be taken. See Defect [DE1175](https://rally1.rallydev.com/#/26148394249d/detail/defect/34720562832)

###Disk Space: /data <
Either the data set has grown or writes have increased causing additional bin logs records. If space has ramped up quickly, it is more likely bin logs. 

STEPS: [Recover disk space](#recover-disk-space)

###Cluster flow control paused over 50% of the time
The node can not keep up with the amount of write traffic from other cluster nodes, so it is pausing replication. See [Flow control](#flow-control) for more information.

In most cases because of the way zabbix monitoring is setup, it is VERY unlikely to see this message. When flow control is paused, the cluster as a whole locks up and monitoring can't report this trigger. 

#Critical
###Cluster Node not functional
The node has a non-primary wsrep_cluster status. It has been partitioned from the cluster, will not receive traffic and is waiting to resync with the cluster.
No action should be taken, as the node will either rejoin properly or will be replaced with a new server.

CHECK: [Check node health](#check-general-mysql-health)

###Not connected to the cluster
This variable shows if the node is connected to the cluster. If the value is OFF, the node has not yet connected to any of the cluster components. This may be due to misconfiguration.

CHECK: [Check node health](#check-general-mysql-health)

###System: Load Average >
No actions can be taken. Monitor zabbix for other alerts

###System: Swap Space Free <
Swap space has become critically low. It is not required to fix this right away as swap will continue to self manage and keep the services running properly. 

When ready to clear this alert, a MySQL restart is required

STEPS: [Restart MySQL when other nodes are running](#restart-mysql-service-when-other-nodes-are-running)

###Disk Space: #{DISK} <
Either the data set has grown or writes have increased causing additional bin logs records. If space has ramped up quickly, it is more likely bin logs. 

STEPS: [Recover disk space](#recover-disk-space)

###Host Unresponsive
Wait a few minutes for another check. This alert has been known to flap when hitting one failed check. The most common reason is the node is being torn down, purposely or not.

CHECK: [Check node health](#check-general-mysql-health)
CHECK: [Check for autoscaling](#check-aws-for-node-autoscaling)

###Process mysqld not running on {HOSTNAME}

If other cluster nodes are running then 



#Commands/Steps
###Check general MySQL health

 - SSH to all nodes
 - sudo to root
 - Check if mysql is running
	 - `ps -ef | grep mysql`
 - Check processlist
	 - `mysql -e 'show processlist'`
 - Is the node and cluster writable?
	 - `mysql -e 'create database thisisatest1;drop databasethisatest1;'`
	 - See steps for [Unknown command](#unknown-command)
 - Check the error log
	 - `vi /var/log/mysql/mysql-error.log`
	 - See steps for [WSREP: BF lock wait long](#wsrep-bf-lock-wait-long)
 - Check the WSREP state
	 - `show status like 'wsrep_local_state_comment'`
		 - Joining (requesting/receiving State Transfer) - node is joining the cluster
		 - Donor/Desynced - node is the donor to the node joining the cluster
		 - Joined - node has joined the cluster
		 - Synced - node is synced with the cluster

###Stop multi-node writing gracefully

 - SSH to both load balancers
 - SSH to all PXC nodes listed in /etc/haproxy/haproxy.cfg
 - On each PXC node run
	 - `mysql -e "show processlist"`
 - If you see more then 5 or 10 connections from app users on at least two nodes, we need to attempt to move traffic back to one node
 - One each load balancer run the following:
	 - `service haproxy restart`
	 - This will cause connections to be briefly stopped, but it is fine as retries will occur

###Recover disk space
 - SSH to the node
 - sudo to root
 - Show usage
	 - `du -h | grep -E "/lib/mysql$|/log/mysql$"`
 - Take note of usage by ./log/mysql and ./lib/mysql
 - If a majority of space is taken up from /var/lib/mysql then:
	 - `cd /var/lib/mysql`
	 - Show files that can be cleaned up manually
		 - `find mysql-bin.* -mtime +2 -exec ls {} \;`
	 - Verify the current binlog name is NOT in the above list
		 - mysql -e "show master status"
	 - Remove old bin logs
		 - `find mysql-bin.* -mtime +2 -exec rm {} \;`
	 - Repeat the above steps but change the time to +1 if more space is needed
 - If space issues still exist, contact the service PO about potential space issues
 

###Restart MySQL service when other nodes are running
**ONLY run these steps if there are other functional nodes in the cluster**

 - SSH to node 
 - sudo to root
 - Restart MySQL
	 - `service mysql restart & tail -f /var/log/mysql/mysql-error.log`
 - Watch the logs and wait for the below message:
	 - `2015-06-15 18:32:25 3688 [Note] /usr/sbin/mysqld: ready for connections.
Version: '5.6.22-72.0-56-log'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  Percona XtraDB Cluster (GPL), Release rel72.0, Revision 978, WSREP version 25.8, wsrep_25.8.r4150
2015-06-15 18:32:25 3688 [Note] WSREP: inited wsrep sidno 2
2015-06-15 18:32:25 3688 [Note] WSREP: wsrep_notify_cmd is not defined, skipping notification.
2015-06-15 18:32:25 3688 [Note] WSREP: REPL Protocols: 7 (3, 2)
2015-06-15 18:32:25 3688 [Note] WSREP: Service thread queue flushed.
2015-06-15 18:32:25 3688 [Note] WSREP: Assign initial position for certification: 0, protocol version: 3
2015-06-15 18:32:25 3688 [Note] WSREP: Service thread queue flushed.
2015-06-15 18:32:25 3688 [Note] WSREP: Synchronized with group, ready for connections`

###Check AWS for node autoscaling

 - Log into the AWS console
 - Select *Auto Scaling Groups*
 - Select the cluster name
 - All scaling events will show in the window
 - If an autoscale is in process, monitor to see if it's successful

###WSREP: BF lock wait long
This is a situation where a dead lock exists between a local and cluster transaction. In some cases they can clear on its own, but most will need help.

If the cluster is locked up and WSREP: BF lock wait long is found in the error logs:

 - SSH to all nodes in the cluster
 - Try to connect
	 - `mysql`
 - `pkill -9 mysql`
 - If the other nodes were locked up, then should release after killing this cluster node
 - Restart mysql on the instance
	 - Steps: [Restart MySQL when other nodes are running](#restart-mysql-service-when-other-nodes-are-running)
 - In some rare cases, the node could have been fully corrupt and will cause a [SST](#sst---state-snapshot-transfer--) 

###Unknown command
If receiving this error, more than likely wsrep_ready is OFF and commands are being denied due to the node being in an inconsistent state. This error shows up when the cluster is partitioned and has no other nodes to communicate with, either because they are all crashed or network issues. 

**IF this is the last node running** then manually set the node to primary

`mysql -e "SET GLOBAL wsrep_provider_options='pc.bootstrap=true';"`

#Definitions
#####**Flow Control**
Built in functionality to prevent a node from getting to far behind from other nodes. This is a tunable parameter but has pros and cons of allowing too much room to fall behind and not enough. If you don't give enough transactions to fall behind, then the cluster node won't receive any additional writes and will stall the rest of the cluster. If you set the number of transactions too high, you have a potential issue with "dirty" or outdated reads on that node. 
Additional Reading: [Percona XtraDB Cluster - Flow Control](https://www.percona.com/blog/2013/05/02/galera-flow-control-in-percona-xtradb-cluster-for-mysql/)
#####**IST - Incremental state transfer**
A node is re-joining the cluster and only needs the data missed while down to resync. This is the prefered method for rejoining. 

#####**Multi-node writing**
Traffic from the load balancer is writing to multiple cluster nodes. This is a very bad situation as it could cause conflicts between local transactions and cluster transactions.

#####**SST - State snapshot transfer -** 
A node is re-joining the cluster and requires the full data set to join. In most cases SST is done for a new cluster node or when there was an inconsistency in data and/or mysql crash. In some cases a this can take up to 30 minutes per appx 20GB of database size.
Additional Reading: [Percona XtraDB Cluster - SST](https://www.percona.com/doc/percona-xtradb-cluster/5.6/manual/state_snapshot_transfer.html)