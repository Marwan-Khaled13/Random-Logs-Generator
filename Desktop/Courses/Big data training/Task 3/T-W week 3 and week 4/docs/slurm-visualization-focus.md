    # Slurm Visualization Focus: Key Tables, Fields, and Chart Suggestions

    ## 1. Job Statistics (c1_job_table)
    Focus fields:
    - `time_submit`, `time_start`, `time_end`
    - `cpus_req`, `mem_req`
    - `state`
    - `partition`
    - `id_user`, `id_group`, `account`

    Visualization suggestions:
    a. Line chart: Job submissions over time
    b. Stacked bar chart: Job states (running, completed, failed) over time
    c. Heatmap: Job distribution across partitions and time
    d. Pie chart: CPU and memory usage by user/group/account
    e. Histogram: Job duration distribution

    ## 2. Resource Utilization (c1_usage_hour_table or c1_usage_day_table)
    Focus fields:
    - `time_start`
    - `id_tres`
    - `count`
    - `alloc_secs`, `down_secs`, `idle_secs`, `over_secs`

    Visualization suggestions:
    a. Stacked area chart: Resource allocation over time (allocated, idle, down)
    b. Line chart: Cluster utilization percentage over time
    c. Bar chart: Average daily/weekly resource usage by TRES type

    ## 3. Quality of Service (qos_table and c1_job_table)
    Focus fields:
    - QoS name and ID from `qos_table`
    - Job counts and resource usage from `c1_job_table` linked by `id_qos`

    Visualization suggestions:
    a. Grouped bar chart: Job counts by QoS
    b. Stacked area chart: Resource usage by QoS over time

    ## 4. User and Group Statistics (user_table, c1_job_table)
    Focus fields:
    - User/group names from `user_table`
    - Job and resource usage data from `c1_job_table`

    Visualization suggestions:
    a. Treemap: Job count or CPU hours by user/group
    b. Bubble chart: Users plotted by job count, average job duration, and total CPU hours

    ## 5. Node Status and Events (c1_event_table)
    Focus fields:
    - `time_start`, `time_end`
    - `node_name`
    - `state`
    - `reason`

    Visualization suggestions:
    a. Gantt chart: Node status over time
    b. Pie chart: Distribution of node states
    c. Bar chart: Frequency of different event reasons

    ## 6. Job Steps (c1_step_table)
    Focus fields:
    - `time_start`, `time_end`
    - `task_cnt`
    - `user_sec`, `sys_sec`
    - `max_rss`, `ave_rss`
    - `max_disk_read`, `max_disk_write`

    Visualization suggestions:
    a. Scatter plot: Task count vs. job duration
    b. Stacked bar chart: User time vs. system time for jobs
    c. Histogram: Distribution of memory usage (RSS) across job steps
    d. Bubble chart: Job steps by CPU time, memory usage, and disk I/O

    ## 7. Association Usage (c1_assoc_usage_day_table or c1_assoc_usage_month_table)
    Focus fields:
    - `time_start`
    - `id` (association ID)
    - `id_tres`
    - `alloc_secs`

    Visualization suggestions:
    a. Heatmap: Resource allocation by association over time
    b. Stacked area chart: TRES usage by association
    c. Bar chart: Top N associations by resource consumption

    ## 8. Cluster Comparison (cluster_table and usage tables)
    If you have multiple clusters, you can compare their usage:

    Visualization suggestions:
    a. Grouped bar chart: Resource utilization across different clusters
    b. Line chart: Job submission rates for different clusters over time
    c. Radar chart: Comparing cluster performance metrics
