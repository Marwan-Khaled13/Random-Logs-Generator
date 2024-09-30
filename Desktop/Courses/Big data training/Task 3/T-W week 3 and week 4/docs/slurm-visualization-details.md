# Detailed Slurm Visualizations: Plot Types and Data Considerations

## 1. Job Submissions Over Time

Plot Type: Line Chart

Data Considerations:
- Use the `time_submit` field from `c1_job_table`
- Group submissions by day or hour, depending on your desired granularity
- Consider using a rolling average to smooth out short-term fluctuations

## 2. Job States Over Time

Plot Type: Stacked Bar Chart or Stacked Area Chart

Data Considerations:
- Use `time_start` and `state` fields from `c1_job_table`
- Group jobs by day and state
- You may need to map numerical state values to human-readable labels

## 3. Job Distribution Across Partitions

Plot Type: Heatmap

Data Considerations:
- Use `time_start` and `partition` fields from `c1_job_table`
- Group jobs by day and partition
- Consider using a logarithmic color scale if job counts vary widely

## 4. CPU and Memory Usage by User/Group/Account

Plot Type: Pie Chart or Treemap

Data Considerations:
- Use `id_user`, `id_group`, or `account` along with `cpus_req` and `mem_req` from `c1_job_table`
- Sum up CPU and memory usage for each user/group/account
- Consider creating separate charts for CPU and memory

## 5. Job Duration Distribution

Plot Type: Histogram

Data Considerations:
- Calculate job duration using `time_end` - `time_start` from `c1_job_table`
- Consider using log scale for duration if you have a wide range of job lengths
- You might want to filter out extremely short or long jobs as outliers

## 6. Resource Allocation Over Time

Plot Type: Stacked Area Chart

Data Considerations:
- Use `time_start`, `alloc_secs`, `down_secs`, `idle_secs` from `c1_usage_hour_table` or `c1_usage_day_table`
- You'll need to decide on which TRES (Trackable RESources) to focus on (e.g., CPU, GPU, Memory)
- Convert seconds to more readable units (e.g., core-hours)

## 7. Cluster Utilization Percentage

Plot Type: Line Chart

Data Considerations:
- Calculate utilization as `alloc_secs / (alloc_secs + idle_secs + down_secs)` from `c1_usage_hour_table` or `c1_usage_day_table`
- Consider using a rolling average to smooth out short-term fluctuations
- You might want to overlay a target utilization line


## 8. Job Counts by QoS

Plot Type: Grouped Bar Chart

Data Considerations:
- Join `c1_job_table` with `qos_table` using `id_qos`
- Group job counts by QoS and possibly by time period (e.g., monthly)
- Consider sorting QoS by job count for better readability

## 9. User Resource Usage

Plot Type: Bubble Chart

Data Considerations:
- Calculate metrics like job count, average duration, and total CPU hours for each user from `c1_job_table`
- Consider using log scales if values vary widely across users
- You might want to filter to top N users by some metric to avoid overcrowding


## 10. Node Status Over Time

Plot Type: Gantt Chart

Data Considerations:
- Use `time_start`, `time_end`, `node_name`, and `state` from `c1_event_table`
- You might need to create continuous state periods from individual events
- Consider color-coding different node states