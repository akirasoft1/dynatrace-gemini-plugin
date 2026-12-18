# Google Cloud queries

These need the Dynatrace Google Cloud integration. An empty result means no data, not no resources.

## What is monitored

```dql
smartscapeNodes "GCP_*"
| summarize resources = count(), by:{type}
| sort resources desc
| limit 40
```

## Cloud Run

Instances that run with few requests point to a minimum instance count that is too high. Billable time is the better
cost signal where it is available.

```dql
timeseries {
    instances = avg(cloud.gcp.cloud_run_revision.run_googleapis_com.container.instance_count),
    requests = sum(cloud.gcp.cloud_run_revision.run_googleapis_com.request_count, default:0)
  },
  by:{dt.smartscape_source.id}, from:now()-7d, interval:1h
| fieldsAdd revision = getNodeName(dt.smartscape_source.id), avg_instances = arrayAvg(instances),
    total_requests = arraySum(requests)
| fields revision, avg_instances, total_requests
| sort total_requests asc
| limit 20
```

## Cloud SQL

Judge size by CPU. Memory is normally close to full because the database uses it as cache, so high memory use alone
is not a problem and not a reason to resize.

```dql
timeseries {
    cpu = avg(cloud.gcp.cloudsql_database.cloudsql_googleapis_com.database.cpu.utilization),
    cpu_peak = max(cloud.gcp.cloudsql_database.cloudsql_googleapis_com.database.cpu.utilization),
    cores = avg(cloud.gcp.cloudsql_database.cloudsql_googleapis_com.database.cpu.reserved_cores),
    disk = avg(cloud.gcp.cloudsql_database.cloudsql_googleapis_com.database.disk.utilization)
  },
  by:{dt.smartscape_source.id}, from:now()-7d, interval:1h
| fieldsAdd database = getNodeName(dt.smartscape_source.id), cpu_avg_pct = 100 * arrayAvg(cpu),
    cpu_peak_pct = 100 * arrayMax(cpu_peak), reserved_cores = arrayAvg(cores), disk_pct = 100 * arrayAvg(disk)
| fields database, reserved_cores, cpu_avg_pct, cpu_peak_pct, disk_pct
| sort cpu_avg_pct asc
| limit 20
```

## Compute Engine

Names that start with `gke-` are GKE nodes. Handle those through the cluster's node pool, not as single machines.

```dql
timeseries {
    cpu = avg(cloud.gcp.gce_instance.compute_googleapis_com.instance.cpu.utilization),
    cpu_peak = max(cloud.gcp.gce_instance.compute_googleapis_com.instance.cpu.utilization)
  },
  by:{dt.smartscape_source.id}, from:now()-7d, interval:1h
| fieldsAdd instance = getNodeName(dt.smartscape_source.id), cpu_avg_pct = 100 * arrayAvg(cpu),
    cpu_peak_pct = 100 * arrayMax(cpu_peak)
| fields instance, cpu_avg_pct, cpu_peak_pct
| sort cpu_avg_pct asc
| limit 20
```
