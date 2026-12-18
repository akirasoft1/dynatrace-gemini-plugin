# SLO queries

Based on the [Dynatrace SLO documentation](https://docs.dynatrace.com/latest/operate/service-level-objectives-overview).
Replace the `<PLACEHOLDERS>`. All results are calculated values, not the status of a saved SLO.

## Burn rate over time

Shows when the budget was being used. Dynatrace suggests alerting on a one-hour burn rate of about 10 to 14.

```dql
timeseries {
    requests = sum(dt.service.request.count),
    failed = sum(dt.service.request.failure_count, default:0)
  },
  by:{dt.smartscape.service},
  filter:{in(dt.smartscape.service, {toSmartscapeId("<SERVICE_ID>")})},
  from:now()-24h, interval:1h
| fieldsAdd service = getNodeName(dt.smartscape.service), target = <TARGET>
| fieldsAdd sli = 100.0 * (requests[] - failed[]) / requests[]
| fieldsAdd burn_rate = (100 - sli[]) / (100 - target)
| fields timeframe, interval, service, sli, burn_rate
```

## Latency objective, by request

The share of requests answered within a limit, for example "95% of requests in under 500 ms". It reads spans, so keep
the period to 24 hours or less. Traces can be sampled, so call the result an estimate.

```dql
fetch spans, from:now()-2h
| filter dt.smartscape.service == toSmartscapeId("<SERVICE_ID>") and request.is_root_span == true
| summarize requests = count(), fast = countIf(duration <= <LATENCY_MS> * 1ms)
| fieldsAdd sli = 100.0 * fast / requests, target = <TARGET>
| fieldsAdd budget_left_points = sli - target, burn_rate = (100 - sli) / (100 - target)
```

## Latency objective, by time slot

The share of 5-minute slots in which the average response time met the limit. It works for longer periods. Response
time is stored in microseconds. Slots without requests are left out.

```dql
timeseries latency = avg(dt.service.request.response_time),
  by:{dt.smartscape.service},
  filter:{in(dt.smartscape.service, {toSmartscapeId("<SERVICE_ID>")})},
  from:now()-24h, interval:5m
| fieldsAdd measured = arrayRemoveNulls(latency)
| fieldsAdd good = arraySize(arrayRemoveNulls(iCollectArray(if(measured[] <= <LATENCY_MS> * 1000, 1))))
| fieldsAdd sli = 100.0 * good / arraySize(measured), target = <TARGET>
| fieldsAdd service = getNodeName(dt.smartscape.service), budget_left_points = sli - target
| fields service, slots = arraySize(measured), good, sli, target, budget_left_points
```

## Burn-rate alerts

Teams that follow the Dynatrace recommendation put the SLO's name on their burn-rate alerts. An empty result only
means that no such alert fired or that the name was not added.

```dql
fetch events, from:now()-7d
| filter isNotNull(slo.name)
| summarize alerts = count(), last_seen = max(timestamp), by:{slo.name, event.type, event.status}
| sort last_seen desc
| limit 20
```
