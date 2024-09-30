# Slurm Workload Balancer Database Schema Documentation

## Table: acct_table
This table stores information about accounts in the Slurm system.

Fields:
- `creation_time` (bigint unsigned): Timestamp of when the account was created.
- `mod_time` (bigint unsigned): Timestamp of when the account was last modified.
- `deleted` (tinyint): Flag indicating if the account has been deleted (0 = active, 1 = deleted).
- `name` (tinytext): Name of the account.
- `description` (text): Description of the account.
- `organization` (text): Organization associated with the account.

## Table: c1_assoc_table
This table stores associations between users, accounts, and partitions for cluster 'c1'.

Fields:
- `creation_time` (bigint unsigned): Timestamp of when the association was created.
- `mod_time` (bigint unsigned): Timestamp of when the association was last modified.
- `deleted` (tinyint): Flag indicating if the association has been deleted.
- `is_def` (tinyint): Flag indicating if this is the default association.
- `id_assoc` (int unsigned): Unique identifier for the association.
- `user` (tinytext): Username associated with this association.
- `acct` (tinytext): Account name associated with this association.
- `partition` (tinytext): Partition name associated with this association.
- `parent_acct` (tinytext): Parent account name (for hierarchical accounts).
- `lft`, `rgt` (int): Left and right values for nested set model (used for hierarchical data).
- `shares` (int): Fair share allocation for this association.
- `max_jobs`, `max_submit_jobs` (int): Maximum number of running and submitted jobs allowed.
- `max_tres_pj`, `max_tres_pn`, `max_tres_mins_pj`, `max_tres_run_mins` (text): TRES (Trackable RESources) limits.
- `max_wall_pj` (int): Maximum wall time per job.
- `grp_jobs`, `grp_submit_jobs` (int): Group limits for running and submitted jobs.
- `grp_tres`, `grp_tres_mins`, `grp_tres_run_mins` (text): Group TRES limits.
- `grp_wall` (int): Group wall time limit.
- `def_qos_id` (int): Default Quality of Service ID.
- `qos`, `delta_qos` (blob): Quality of Service and Delta QoS information.

## Table: c1_assoc_usage_day_table, c1_assoc_usage_hour_table, c1_assoc_usage_month_table
These tables store usage statistics for associations at different time granularities (day, hour, month) for cluster 'c1'.

Fields:
- `creation_time`, `mod_time` (bigint unsigned): Creation and modification timestamps.
- `deleted` (tinyint): Deletion flag.
- `id` (int unsigned): Association ID.
- `id_tres` (int): TRES ID.
- `time_start` (bigint unsigned): Start time of the usage period.
- `alloc_secs` (bigint unsigned): Allocated seconds for the TRES.

## Table: c1_event_table
This table stores events related to nodes in cluster 'c1'.

Fields:
- `time_start`, `time_end` (bigint unsigned): Start and end times of the event.
- `node_name` (tinytext): Name of the node.
- `cluster_nodes` (text): Affected cluster nodes.
- `reason` (tinytext): Reason for the event.
- `reason_uid` (int unsigned): User ID associated with the reason.
- `state` (smallint unsigned): State of the node during the event.
- `tres` (text): TRES information related to the event.

## Table: c1_job_table
This table stores information about jobs run on cluster 'c1'.

Fields:
- `job_db_inx` (bigint unsigned): Unique job database index.
- `mod_time` (bigint unsigned): Last modification time.
- `deleted` (tinyint): Deletion flag.
- `account` (tinytext): Account associated with the job.
- `admin_comment` (text): Administrator comments.
- `array_task_str`, `array_max_tasks`, `array_task_pending` (text, int unsigned): Job array information.
- `cpus_req` (int unsigned): CPUs requested for the job.
- `derived_ec`, `exit_code` (int unsigned): Exit codes.
- `job_name` (tinytext): Name of the job.
- `id_assoc`, `id_array_job`, `id_array_task`, `id_job`, `id_qos`, `id_resv`, `id_wckey`, `id_user`, `id_group` (int unsigned): Various ID fields.
- `kill_requid` (int): User ID requesting job termination.
- `mem_req` (bigint unsigned): Memory requested.
- `nodelist`, `nodes_alloc`, `node_inx` (text, int unsigned): Node allocation information.
- `partition` (tinytext): Partition where the job ran.
- `priority` (int unsigned): Job priority.
- `state` (int unsigned): Job state.
- `timelimit` (int unsigned): Time limit for the job.
- `time_submit`, `time_eligible`, `time_start`, `time_end`, `time_suspended` (bigint unsigned): Various time fields.
- `gres_req`, `gres_alloc`, `gres_used` (text): Generic Resource (GRES) information.
- `wckey` (tinytext): Workload Characterization Key.
- `track_steps` (tinyint): Flag to indicate if job steps are tracked.
- `tres_alloc`, `tres_req` (text): TRES allocation and request information.

## Table: c1_last_ran_table
This table keeps track of when various rollup operations were last performed for cluster 'c1'.

Fields:
- `hourly_rollup`, `daily_rollup`, `monthly_rollup` (bigint unsigned): Timestamps of last rollup operations.

## Table: c1_step_table
This table stores information about job steps for cluster 'c1'.

Fields:
- `job_db_inx` (bigint unsigned): Job database index.
- `deleted` (tinyint): Deletion flag.
- `exit_code` (int): Exit code of the step.
- `id_step` (int): Step ID.
- `kill_requid` (int): User ID requesting step termination.
- `nodelist`, `nodes_alloc`, `node_inx` (text, int unsigned): Node allocation information.
- `state` (smallint unsigned): State of the step.
- `step_name` (text): Name of the step.
- `task_cnt`, `task_dist` (int unsigned, smallint): Task count and distribution.
- `time_start`, `time_end`, `time_suspended` (bigint unsigned): Timing information.
- `user_sec`, `user_usec`, `sys_sec`, `sys_usec` (int unsigned): User and system time usage.
- `max_pages`, `max_pages_task`, `max_pages_node`, `ave_pages` (int unsigned, double unsigned): Page usage statistics.
- `max_rss`, `max_rss_task`, `max_rss_node`, `ave_rss` (bigint unsigned, int unsigned, double unsigned): RSS usage statistics.
- `max_vsize`, `max_vsize_task`, `max_vsize_node`, `ave_vsize` (bigint unsigned, int unsigned, double unsigned): Virtual memory usage statistics.
- `min_cpu`, `min_cpu_task`, `min_cpu_node`, `ave_cpu` (int unsigned, double unsigned): CPU usage statistics.
- `act_cpufreq`, `consumed_energy` (double unsigned): CPU frequency and energy consumption.
- `req_cpufreq_min`, `req_cpufreq`, `req_cpufreq_gov` (int unsigned): Requested CPU frequency information.
- `max_disk_read`, `max_disk_read_task`, `max_disk_read_node`, `ave_disk_read` (double unsigned, int unsigned): Disk read statistics.
- `max_disk_write`, `max_disk_write_task`, `max_disk_write_node`, `ave_disk_write` (double unsigned, int unsigned): Disk write statistics.
- `tres_alloc` (text): TRES allocation information.

## Table: c1_usage_day_table, c1_usage_hour_table, c1_usage_month_table
These tables store usage statistics for the entire cluster 'c1' at different time granularities.

Fields:
- `creation_time`, `mod_time` (bigint unsigned): Creation and modification timestamps.
- `deleted` (tinyint): Deletion flag.
- `id_tres` (int): TRES ID.
- `time_start` (bigint unsigned): Start time of the usage period.
- `count` (bigint unsigned): Count of the TRES.
- `alloc_secs`, `down_secs`, `pdown_secs`, `idle_secs`, `resv_secs`, `over_secs` (bigint unsigned): Various usage statistics in seconds.

## Table: c1_wckey_table
This table stores Workload Characterization Keys for cluster 'c1'.

Fields:
- `creation_time`, `mod_time` (bigint unsigned): Creation and modification timestamps.
- `deleted` (tinyint): Deletion flag.
- `is_def` (tinyint): Flag indicating if this is the default WCKey.
- `id_wckey` (int unsigned): Unique identifier for the WCKey.
- `wckey_name` (tinytext): Name of the WCKey.
- `user` (tinytext): User associated with the WCKey.

## Table: cluster_table
This table stores information about clusters in the Slurm system.

Fields:
- `creation_time`, `mod_time` (bigint unsigned): Creation and modification timestamps.
- `deleted` (tinyint): Deletion flag.
- `name` (tinytext): Name of the cluster.
- `control_host`, `control_port` (tinytext, int unsigned): Control host and port information.
- `last_port` (int unsigned): Last used port.
- `rpc_version` (smallint unsigned): RPC version used by the cluster.
- `classification`, `dimensions` (smallint unsigned): Classification and dimensions of the cluster.
- `plugin_id_select` (smallint unsigned): Plugin ID for node selection.
- `flags` (int unsigned): Cluster flags.
- `federation` (tinytext): Federation information.
- `fed_id`, `fed_state`, `fed_weight` (int unsigned, smallint unsigned): Federation-related fields.

## Table: qos_table
This table stores Quality of Service (QoS) configurations.

Fields:
- `creation_time`, `mod_time` (bigint unsigned): Creation and modification timestamps.
- `deleted` (tinyint): Deletion flag.
- `id` (int): Unique identifier for the QoS.
- `name` (tinytext): Name of the QoS.
- `description` (text): Description of the QoS.
- `flags` (int unsigned): QoS flags.
- `grace_time` (int unsigned): Grace time for the QoS.
- Various `max_*` and `grp_*` fields: Limits and constraints for the QoS.
- `preempt`, `preempt_mode` (text, int): Preemption configuration.
- `priority` (int unsigned): Priority of the QoS.
- `usage_factor`, `usage_thres` (double): Usage factor and threshold for the QoS.

## Table: table_defs_table
This table stores definitions of other tables in the database.

Fields:
- `creation_time`, `mod_time` (int unsigned): Creation and modification timestamps.
- `table_name` (text): Name of the table being defined.
- `definition` (text): SQL definition of the table.

## Table: tres_table
This table stores Trackable RESources (TRES) definitions.

Fields:
- `creation_time` (bigint unsigned): Creation timestamp.
- `deleted` (tinyint): Deletion flag.
- `id` (int): Unique identifier for the TRES.
- `type` (tinytext): Type of the TRES (e.g., cpu, mem, node).
- `name` (tinytext): Name of the TRES.

## Table: txn_table
This table stores transactions or changes made to the Slurm configuration.

Fields:
- `id` (int): Unique identifier for the transaction.
- `timestamp` (bigint unsigned): Timestamp of the transaction.
- `action` (smallint): Type of action performed.
- `name` (text): Name or description of the transaction.
- `actor` (tinytext): User or entity that performed the action.
- `cluster` (tinytext): Cluster affected by the transaction.
- `info` (blob): Additional information about the transaction.

## Table: user_table
This table stores information about users in the Slurm system.

Fields:
- `creation_time`, `mod_time` (bigint unsigned): Creation and modification timestamps.
- `deleted` (tinyint): Deletion flag.
- `name` (tinytext): Username.
- `admin_level` (smallint): Administrative level of the user.
