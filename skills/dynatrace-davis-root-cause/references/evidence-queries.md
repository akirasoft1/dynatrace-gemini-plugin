# Evidence queries

Replace the `<PLACEHOLDERS>` with values from the problem record. Use UTC timestamps such as `2026-12-18T05:00:00Z`.

## Failed requests by endpoint

Shows which endpoint fails, with which status, and one exception message. Use the root cause service's ID.

```dql
fetch spans, from:toTimestamp("<START>"), to:toTimestamp("<END>")
| filter dt.smartscape.service == toSmartscapeId("<SERVICE_ID>") and request.is_root_span == true
| summarize requests = count(), failed = countIf(request.is_failed == true),
    p95_ms = percentile(duration, 95) / 1000000,
    example_trace = takeAny(if(request.is_failed == true, trace.id)), by:{endpoint.name}
| fieldsAdd failure_pct = round(100.0 * failed / requests, decimals:2)
| sort failed desc
| limit 10
```

## Exceptions

```dql
fetch spans, from:toTimestamp("<START>"), to:toTimestamp("<END>")
| filter dt.smartscape.service == toSmartscapeId("<SERVICE_ID>") and isNotNull(span.events)
| expand event = span.events
| filter isNotNull(event[exception.type])
| summarize occurrences = count(), by:{type = event[exception.type], message = event[exception.message]}
| sort occurrences desc
| limit 10
```

## Failure rate over time

Confirms when the failure started and whether it continues. Values are per 5 minutes.

```dql
timeseries {
    requests = sum(dt.service.request.count),
    failed = sum(dt.service.request.failure_count, default:0)
  },
  filter:{dt.smartscape.service == toSmartscapeId("<SERVICE_ID>")},
  from:toTimestamp("<START>"), to:toTimestamp("<END>"), interval:5m
| fieldsAdd failure_pct = 100.0 * failed[] / requests[]
```

## Changes outside the namespace

Use it when the namespace shows no change, or when the problem is not on Kubernetes. These events often have no
Kubernetes fields, so compare names before you link one to the problem.

```dql
fetch events, from:toTimestamp("<START>") - 2h, to:toTimestamp("<END>")
| filter event.kind == "DAVIS_EVENT"
| filter in(event.type, {"CUSTOM_DEPLOYMENT", "CUSTOM_CONFIGURATION", "PROCESS_RESTART"})
    or endsWith(event.name, "spec change")
| summarize first_seen = min(event.start), last_seen = max(event.start), records = count(),
    by:{event.type, event.name, version, k8s.cluster.name, k8s.namespace.name}
| sort last_seen desc
| limit 20
```

## Callers and dependencies

`calls` edges connect services. If nothing is returned, say that the topology is unknown.

```dql
smartscapeEdges "calls"
| filter source_id == toSmartscapeId("<SERVICE_ID>") or target_id == toSmartscapeId("<SERVICE_ID>")
| fieldsAdd source = getNodeName(source_id), target = getNodeName(target_id)
| fields source, source_id, target, target_id
| limit 30
```

## Kubernetes restarts

```dql
timeseries restarts = sum(dt.kubernetes.container.restarts),
  by:{k8s.cluster.name, k8s.namespace.name, k8s.workload.name},
  filter:{k8s.namespace.name == "<NAMESPACE>"},
  from:toTimestamp("<START>"), to:toTimestamp("<END>"), interval:5m
| fieldsAdd total = arraySum(restarts)
| filter total > 0
| fields k8s.cluster.name, k8s.namespace.name, k8s.workload.name, total
| sort total desc
| limit 10
```

## Kubernetes events

```dql
fetch events, from:toTimestamp("<START>"), to:toTimestamp("<END>")
| filter k8s.namespace.name == "<NAMESPACE>" and event.kind == "DAVIS_EVENT"
| summarize occurrences = count(), last_seen = max(timestamp), by:{event.type, event.name, k8s.workload.name}
| sort occurrences desc
| limit 15
```

## Other problems in the same window

```dql
fetch dt.davis.problems, from:toTimestamp("<START>"), to:toTimestamp("<END>")
| filter not(dt.davis.is_duplicate) and display_id != "<PROBLEM_ID>"
| fields display_id, event.name, event.category, event.status, event.start, root_cause_entity_name, affected_entity_names
| sort event.start asc
| limit 30
```

## Recurrence

A problem that starts at the same time every day points to something scheduled, such as a job or an automated change.

```dql
fetch dt.davis.problems, from:now()-30d
| filter not(dt.davis.is_duplicate) and root_cause_entity_id == "<ROOT_CAUSE_ID>"
| fields display_id, event.name, event.status, event.start, event.end
| sort event.start desc
| limit 30
```
