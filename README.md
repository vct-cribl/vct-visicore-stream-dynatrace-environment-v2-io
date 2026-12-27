# VisiCore - Dynatrace Environment

## About this Pack

Collects from the Dynatrace Environment API v2: problems, events, vulnerabilities and attacks as they happen, and the
list of hosts, SLOs, releases and network zones on every run. Each item becomes one event.

For metrics, use the [Dynatrace Metrics Pack][metrics].

## Deployment

The oldest Cribl version that works is `minLogStreamVersion` in `package.json`. Use 4.21.2 if you can: it fixes a bug that made a Destination's persistent queue
send some events twice.

1. In Cribl, open **Processing > Packs** and add the Pack.
2. In the Pack, open **Knowledge > Variables** and set the three connection variables below.
3. Commit and deploy.

| Variable | Classic or personal token | Platform token |
| --- | --- | --- |
| `vct_dynatrace_url` | `https://{env}.live.dynatrace.com/api/v2` | `https://{env}.apps.dynatrace.com/platform/classic/environment-api/v2` |
| `vct_dynatrace_auth_scheme` | `Api-Token` | `Bearer` |
| `vct_dynatrace_token` | The token | The token |

Keep the token in the variable. Cribl encrypts it there. The token needs the read scope of every API you collect. For a
classic token these are `problems.read`, `events.read`, `securityProblems.read`, `attacks.read`, `entities.read`,
`slo.read`, `releases.read` and `networkZones.read`.

### Send the events to your Destination

The Pack includes Collectors but no Destination. Its events go to your Worker Group's Routes, so one of those must send
them to your Destination. Don't also select the Pack as a Pipeline in a Worker Group Route: its events would be processed
twice.

A Collector's memory moves on when data is collected, not when it is delivered. To protect data on its way out, turn on a
[persistent queue][queue] in your Destination and set its **Mode** to **Always On**.

### Pick a Collector

| Collector | Collects | Schedule |
| --- | --- | --- |
| `vct_in_dynatrace_environment_changes` | What happened since the last run | Every 5 minutes |
| `vct_in_dynatrace_environment_inventory` | The full list, on every run | Every hour |

1. In the Pack, open **Sources > Collectors > REST** and open the Collector.
2. In **Discover result**, delete the lines of the APIs you do not want. An API that your token cannot read fails alone.
   The others carry on.
3. Do a **Preview** run, turn on the schedule, then commit and deploy.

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
| `id` | The name of the API in its URL. It is also the end of the `datatype`, and the name under which Cribl remembers the last run |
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

When you change what a line collects, give it a new `id`. The old `id` still remembers its last run.

### If you use Splunk

Splunk stores data in an `index` and labels it with a `sourcetype`. The Pack leaves both out by default. To add them,
set `vct_enable_splunk_fields` to `true`, and the index in `vct_index_dynatrace_environment`. The `sourcetype` is then
the same as the `datatype`.

## How it avoids duplicates and gaps

- Every run reads one window of whole minutes. The next window starts exactly where the last one ended.
- The window ends 5 minutes behind the clock, so that late items have time to arrive.
- Dynatrace also returns everything that is still open. The Pipeline drops what neither started nor ended in the window.
- Cribl remembers the end of the window only after the last page. If a page fails, the next run collects the window
  again. Nothing is lost, but the pages before the failed one arrive twice.
- Collection starts with the first run that succeeds. It does not go back for a failed first run.
- After a long outage, one run goes back at most 24 hours. Change this with `vct_dynatrace_max_catchup_seconds`.

**Keep these settings if you clone a Collector:** max concurrent runs `1`, skippable on, resume missed runs off, and
disable time filter on.

To collect changes less often, change the cron schedule and *Earliest* together. *Earliest* is the interval plus 5
minutes: for every 15 minutes, use `*/15 * * * *` and `-20m@m`.

## Sample events

The samples are pages that the Collectors read from the public Dynatrace Playground, as they reach the Pipelines. Names,
IDs and addresses are replaced with made-up ones.

| Sample | Shows |
| --- | --- |
| `vct_dynatrace_environment_changes` | 28 pages of problems, events, vulnerabilities and attacks |
| `vct_dynatrace_environment_inventory` | 20 pages of hosts, SLOs, releases and network zones |

The Pipelines need the fields that a Collector adds, so do not use the samples in a Datagen Source.

## Upgrades

See [Upgrade an Existing Pack][upgrade] in the Cribl docs.

## Release Notes

### Version 0.2.0 - 2026-12-27

- Changes and inventory each have their own Route, Pipeline and `datatype` variable
- New sample events for every API, one file for each Pipeline
- The README says how events leave the Pack

### Version 0.1.0 - 2026-12-23

- Initial release

## Authors

- Jacob Evans - VisiCore Tech - <CriblPacks@VisiCoreTech.com>

## Contributing to the Pack

Open an issue or a pull request in the [Pack's repository][repository].

## License

This Pack uses the following license: [Apache 2.0](https://www.apache.org/licenses/LICENSE-2.0).

[metrics]: https://github.com/vct-cribl/vct-visicore-stream-dynatrace-metrics-v2-io
[queue]: https://docs.cribl.io/stream/persistent-queues-destinations/
[repository]: https://github.com/vct-cribl/vct-visicore-stream-dynatrace-environment-v2-io
[upgrade]: https://docs.cribl.io/stream/packs/#upgrading
