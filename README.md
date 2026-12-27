# VisiCore - Dynatrace Environment

## About this Pack

Collects from the Dynatrace Environment API v2. Each item becomes one event.

| Collector | Collects | Schedule |
| --- | --- | --- |
| `vct_in_dynatrace_environment_changes` | Problems, events, vulnerabilities and attacks since the last run | Every 5 minutes |
| `vct_in_dynatrace_environment_inventory` | The full list of hosts, SLOs, releases and network zones | Every hour |

For metrics, use the [Dynatrace Metrics Pack][metrics].

## Deployment

1. Set the connection variables:

   | Variable | Classic or personal token | Platform token |
   | --- | --- | --- |
   | `vct_dynatrace_url` | `https://{env}.live.dynatrace.com/api/v2` | `https://{env}.apps.dynatrace.com/platform/classic/environment-api/v2` |
   | `vct_dynatrace_auth_scheme` | `Api-Token` | `Bearer` |
   | `vct_dynatrace_token` | The token | The token |

   The token needs the read scope of every API you collect. For a classic token these are `problems.read`,
   `events.read`, `securityProblems.read`, `attacks.read`, `entities.read`, `slo.read`, `releases.read` and
   `networkZones.read`.

2. In each Collector's **Discover result**, keep the lines of the APIs you want and delete the rest. Then turn on its
   schedule.
3. Route the events to your Destination by [`datatype`](#know-what-you-get) or by `__packsource`. The second is
   `vct-visicore-stream-dynatrace-environment-v2-io.changes` or `.inventory`.

## Usage

### Know what you get

| `datatype` | One event when | Time of the event |
| --- | --- | --- |
| `dynatrace:problems` | A problem starts, and again when it ends | The start, then the end |
| `dynatrace:events` | An event starts, and again when it ends | The start, then the end |
| `dynatrace:securityProblems` | Dynatrace updates a vulnerability | The update |
| `dynatrace:attacks` | An attack happens | The attack |
| `dynatrace:entities`, `dynatrace:slo`, `dynatrace:releases`, `dynatrace:networkZones` | Every run | The run |

A problem that starts and ends between two runs arrives once. Changes to a problem while it is open, such as a new root
cause, arrive with its end.

**Some events arrive only when they end.** Dynatrace can publish an event long after the start time that it gives it. In
a 75-minute test on the Dynatrace Playground, 31 of 88 events appeared more than 5 minutes after their start, the latest
after 16 minutes. The run for that time is over by then. All ends, and all problems, appeared within 4 minutes. To
get those starts too, clone the Collector, keep only the `events` line in the clone, and delete that line in the original.
In the clone, set *Latest* to `-20m@m` and *Earliest* to `-25m@m`.

### Add another API

Each API is one line in **Discover result**. To add one, copy a line and change its keys:

| Key | Meaning |
| --- | --- |
| `id` | The name of the API in its URL. It is also the end of the `datatype`, and the key of the saved state |
| `start`, `end` | Only for changes: the fields that hold the start and end time |
| `pageSize` | The most the API allows. For SLOs with `evaluate=true` that is 25 |
| `list` | Only if the list in the answer has another name than the `id` |
| `path` | Only if the URL has another name than the `id` |
| `query` | Extra parameters, URL-encoded, such as a filter |

These two lines are ready to use. The first needs a token that can read audit logs. The second collects only one kind of
event, under its own `id`:

```json
{ "id": "auditlogs", "list": "auditLogs", "start": "timestamp", "pageSize": 1000 }
{ "id": "availability", "path": "events", "list": "events", "start": "startTime", "end": "endTime", "pageSize": 1000,
  "query": "eventSelector=eventType(%22AVAILABILITY_EVENT%22)" }
```

When you change what a line collects, give it a new `id`, so that it starts with a new state.

### Set the Splunk fields

Set `vct_enable_splunk_fields` to `true` to add `index` and `sourcetype`. The index comes from
`vct_index_dynatrace_environment`, and the `sourcetype` is the same as the `datatype`.

## How it avoids duplicates and gaps

- Every run reads one window of whole minutes. The next window starts exactly where the last one ended.
- The window ends 5 minutes behind the clock, so that late items have time to arrive.
- Dynatrace also returns everything that is still open. The Pipeline drops what neither started nor ended in the window.
- The end of the window is saved only after the last page. If a page fails, the next run collects the window again.
  Nothing is lost, but the pages before the failed one arrive twice.
- Collection starts with the first run that succeeds. It does not go back for a failed first run.
- After a long outage, one run goes back at most 24 hours. Change this with `vct_dynatrace_max_catchup_seconds`.

**Keep these settings if you clone a Collector:** max concurrent runs `1`, skippable on, resume missed runs off, and
disable time filter on.

To collect changes less often, change the cron schedule and *Earliest* together. *Earliest* is the interval plus 5
minutes: for every 15 minutes, use `*/15 * * * *` and `-20m@m`.

## Sample events

The samples come from the public Dynatrace Playground.

| Sample | Shows |
| --- | --- |
| `vct_dynatrace_environment_changes` | 28 pages of problems, events, vulnerabilities and attacks |
| `vct_dynatrace_environment_inventory` | 20 pages of hosts, SLOs, releases and network zones |

## Upgrades

See [Upgrade an Existing Pack][upgrade] in the Cribl docs.

## Release Notes

### Version 0.2.0 - 2026-12-27

- Initial release
- Collects problems, events, vulnerabilities and attacks every 5 minutes, and picks up where the last run ended
- Collects the full list of hosts, SLOs, releases and network zones every hour
- Sends each item as one event, with its own `datatype`
- Adds the Splunk `sourcetype` and `index` if you turn that on

## Authors

- Jacob Evans - VisiCore Tech - <CriblPacks@VisiCoreTech.com>

## Contributing to the Pack

Open an issue or a pull request in the [Pack's repository][repository].

## License

This Pack uses the following license: [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0).

[metrics]: https://github.com/vct-cribl/vct-visicore-stream-dynatrace-metrics-v2-io
[repository]: https://github.com/vct-cribl/vct-visicore-stream-dynatrace-environment-v2-io
[upgrade]: https://docs.cribl.io/stream/packs/#upgrading
