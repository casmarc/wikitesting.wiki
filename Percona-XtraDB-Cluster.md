|Severity|Name|
|-----    |-----|
|NA-Info | Local state changed to - Joining a cluster | 
|NA-Info | Local state changed to - node donor/desynced | 
|NA-Warning | CDO: MySQL Galera - 2: pt-table-checksum differences found | 
|Warning | [System: Recently Rebooted](#recently-rebooted) |
|Warning | [InnoDB uncheckpointed bytes in the last 10m > ###MB on]() | 
|Warning | [More than 500 threads on]() | 
|Warning | [Replication conflicts - Wsrep_local_bf_aborts]() | 
|Warning | Thread in state Copying_to_tmp_table for more than 6min on {HOSTNAME} | 
|Warning | Replication conflicts - Wsrep_local_cert_failures | 
|Warning | Server {HOSTNAME} is waiting on table locks | 
|Warning | Load Average >  | 
|Warning | Memory Free <  | 
|Warning | Swap Space Free < ## | 
|Warning | Disk Space: /data < ## | 
|Warning | Cluster replication conflicts - Wsrep_local_bf_aborts | 
|Warning | Cluster flow control paused over 50% of the time | 
|Critical | Cluster Node not functional | 
|Critical | Not connected to the cluster | 
|Critical | System: Load Average > ## | 
|Critical | System: Swap Space Free < ## | 
|Critical | Disk Space: #{DISK} < ## | 
|Host Down | Host Unresponsive | 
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




#Definitions
#####**IST - Incremental state transfer**
A node is re-joining the cluster and only needs the data missed while down to resync. This is the prefered method for rejoining. 

#####**SST - State snapshot transfer -** 
A node is re-joining the cluster and requires the full data set to join. In most cases SST is done for a new cluster node or when there was an inconsistency in data and/or mysql crash. In some cases a this can take up to 30 minutes per appx 20GB of database size.
Additional Reading: [https://www.percona.com/doc/percona-xtradb-cluster/5.6/manual/state_snapshot_transfer.html]()