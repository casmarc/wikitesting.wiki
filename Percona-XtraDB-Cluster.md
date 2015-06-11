|Severity|Name|Action|
|-----    |-----|----|
|NA-Info | Local state changed to - Joining a cluster | |Informational alerts
|NA-Info | Local state changed to - node donor/desynced | |
|NA-Warning | CDO: MySQL Galera - 2: pt-table-checksum differences found | |
|Warning | System: Recently Rebooted | |
|Warning | InnoDB uncheckpointed bytes in the last 10m > 100MB on | |
|Warning | More than 500 threads on | |
|Warning | Replication conflicts - Wsrep_local_bf_aborts | |
|Warning | Thread in state Copying_to_tmp_table for more than 6min on {HOSTNAME} | |
|Warning | Replication conflicts - Wsrep_local_cert_failures | |
|Warning | Server {HOSTNAME} is waiting on table locks | |
|Warning | Load Average >  | |
|Warning | Memory Free <  | |
|Warning | Swap Space Free < ## | |
|Warning | Disk Space: /data < ## | |
|Warning | Cluster replication conflicts - Wsrep_local_bf_aborts | |
|Warning | Cluster flow control paused over 50% of the time | |
|Critical | Cluster Node not functional | |
|Critical | Not connected to the cluster | |
|Critical | System: Load Average > ## | |
|Critical | System: Swap Space Free < ## | |
|Critical | Disk Space: #{DISK} < ## | |
|Host Down | Host Unresponsive | |
|Host Down | Process mysqld not running on {HOSTNAME} | |
|Host Down | Zabbix: Agent Unresponsive | |

# Informational

### Local state changed to - node donor/desynced
No action is needed. This message indicates a backup is in process or the node is syncing another member.

### Recently Rebooted
In most cases a server restart for cloud deployments will fail to boot because of raid and encryption on /data drive. Depending on the shutdown, the node could have also unregistered from chef. 
