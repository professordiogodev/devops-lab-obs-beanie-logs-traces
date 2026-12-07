<p align="center"><img src="assets/banner.svg" alt="Observability: Follow One Order Across Five Services" width="100%"></p>

| | |
|-|-|
| **Time** | 100-120 min |
| **Cost** | free on your own machine (Docker with about 6 GB of memory) |
| **You need** | Docker with Compose v2, git, curl, Python 3 and a terminal |

## How this lab works

1. **Fork** this repository to your own GitHub account (button at the top right).
2. Clone **your fork** in your Ubuntu environment (WSL on Windows, your OrbStack machine on Mac).
3. Read the lab below (the same text is in [`LAB.md`](LAB.md)) and follow the mission. A word in angle brackets in a command, like `<handle>` or `<id>`, is a placeholder: replace it, brackets included, with your own value.
4. Answer the questions in [`SUBMISSION.md`](SUBMISSION.md). Where a question asks for output, paste it in a code block. No screenshots needed.
5. Commit and push. Open the **Actions** tab of your fork (click *I understand my workflows, go ahead and enable them* the first time). The **Lab check** shows what is still missing.
6. When the check is green, **submit the URL of your fork** in the course platform.

> [!NOTE]
> The check only looks at your answers and any files the lab asks you to commit. Your instructor reads your work and may ask you to explain any line.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## 🎬 The situation

<p align="center"><img src="assets/gifs/situation.gif?v=0790e8b6" width="300" alt="A request crossing services with the log lines and trace spans joined by an id"></p>

> *"I ordered a flat white at 10:42, the page hung for a long time, then it said my payment failed. I was charged anyway?"*
>
> - a customer, by e-mail

Behind that one sentence are five services, a database and a payment provider. Your dashboard says the error rate is fine. Your metrics say **something** is slower than usual, but not **which request**, **which service** or **why**.

Metrics answer *"is it broken, and how much?"*. To answer *"what happened to this request?"* you need the other two signals: **logs** (what each service said while handling it) and **traces** (the path of the request through the services, with the time spent in each). Today you build the pipeline for both and join them by one identifier, so that from a log line you can open the trace and from a slow span you can open the logs. The customer gets an answer at the end.

> [!IMPORTANT]
> **Your mission**
> - Start Beanie (it logs one JSON object per line and emits OpenTelemetry traces)
> - Collect the logs of all containers into **Loki** with **Alloy** (you write its pipeline), with the right labels and nothing that explodes cardinality
> - Send the traces through an **OpenTelemetry Collector** (you write its configuration) to **Tempo**
> - Read the provided Grafana provisioning that links a log line to its trace and a span to its logs, and use the links
> - Slow payments down on purpose and find the slow span of one order
> - Tear it all down and prove it

**Time:** 100-120 min | **Cost:** free on your own machine | **You need:** Docker with Compose v2 (about 6 GB of memory), git, curl, Python 3 and a terminal.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 0 - What Beanie gives you

Fork this repository, clone your fork and run `./setup.sh` (without `sudo`). Then start Beanie alone and look at one request:

```bash
docker compose -f compose.beanie.yaml up -d
curl -s -X POST localhost:8000/api/orders -H 'Content-Type: application/json' \
  -d '{"customer": "Ana", "items": [{"item_id": "flat-white", "quantity": 2}]}'
docker compose -f compose.beanie.yaml logs gateway orders payments --no-log-prefix | tail -12
```

Each line is a JSON object with `ts`, `level`, `service`, `msg`, `trace_id` and `span_id`, and the access line of each request (`"msg": "request"`) also has a `request_id`. Find the **same `trace_id`** in the logs of several services. That identifier is the thread you will pull. (`request_id` identifies one HTTP request; the `trace_id` identifies the whole order as it travels through the services.)

> [!NOTE]
> **Think** `request_id` is unique for every request. If you made it a Loki **label**, what would happen to the number of streams after a day of traffic? (Loki indexes labels, not the log text: that is both its strength and its one big rule.)

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 1 - The back end (provided)

<p align="center"><img src="assets/gifs/recon.gif?v=5b623c2a" width="640" alt="Terminal recording: placing an order and reading the JSON log lines of the gateway, orders and payments services"></p>

`compose.observability.yaml` is already written: **Loki** (log storage), **Tempo** (trace storage), the **OpenTelemetry Collector** (receives spans from the services and forwards them) and **Alloy** (reads the containers' logs and ships them to Loki). Read it, together with the configuration of Loki and Tempo (`loki/`, `tempo/`): they are short. The two configurations that matter for this lab, **Alloy's** and **the Collector's**, are yours, in the next parts.

Then copy `.env.example` to `.env` and fill in `OTEL_ENDPOINT`: the address, inside the Compose network, where Beanie must send OTLP/HTTP spans. Compose reads `.env` by itself, which is how the same Beanie file serves a lab with tracing and one without.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 2 - Logs: from container to Loki

Write `alloy/config.alloy` (five components, listed in its comments).

<details>
<summary>Show the Alloy syntax, with the first two components written</summary>

Alloy configuration is a list of **components**. Each has a type and a name (`discovery.docker "containers"`), takes settings, and exposes an output that the next component reads, such as `discovery.docker.containers.targets`. Logs flow with `forward_to = [component.receiver]`:

```text
discovery.docker "containers" {
  host = "unix:///var/run/docker.sock"
  filter {
    name   = "label"
    values = ["com.docker.compose.project=beanie-lt"]
  }
}

discovery.relabel "services" {
  targets = discovery.docker.containers.targets
  rule {
    source_labels = ["__meta_docker_container_label_com_docker_compose_service"]
    target_label  = "service"
  }
}

// next: loki.source.docker (read the logs of these targets, forward them to the next step),
//       loki.process (stage.json to extract level, request_id and trace_id; stage.labels for ONLY level),
//       loki.write (url http://loki:3100/loki/api/v1/push)
```

Settings use `=` and blocks use `{ }` (not YAML). A list is `[ ... ]` and a map is `{ key = "value" }`. Alloy's UI at http://localhost:12345 shows an error next to a broken component.

</details>

Start everything:

```bash
docker compose -f compose.beanie.yaml -f compose.grafana.yaml -f compose.observability.yaml up -d
```

Alloy's own UI (http://localhost:12345, if you published the port) shows the pipeline as a graph. Then ask Loki, with the API or in Grafana (Explore > Loki):

```text
{service="orders"} | json | level="info"
{service=~".+"} |= "flat-white"
```

Take the `trace_id` of one of your orders (from the `order created` line of the orders service) and run:

```text
{service=~".+"} |= "<that trace_id>"
```

You should see the lines of several services, in order. That is the whole order, from every angle.

> [!NOTE]
> **Predict** Which fields of the log line did you make labels in `stage.labels`, and which stayed in the text? What does `| json` do at query time, and what does it cost compared with a label?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 3 - Traces: the Collector and Tempo

Write `otel/collector.yaml` (receivers, processors, exporters, one pipeline).

<details>
<summary>Show the shape of a Collector configuration</summary>

A Collector config has four parts: **receivers** (where data comes in), **processors** (what happens to it on the way), **exporters** (where it goes) and the **`service`** section that connects them into **pipelines**. Defining a component does nothing until a pipeline lists it:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318
processors:
  batch: {}
  # memory_limiter: yours (limit_mib 200, spike_limit_mib 50, check_interval 1s)
exporters:
  otlphttp:
    endpoint: http://tempo:4318
service:
  pipelines:
    traces:
      receivers: [otlp]
      processors: [batch]          # the order of this list is the order of the chain
      exporters: [otlphttp]
```

</details>

The `memory_limiter` comes **first** in the chain: its job is to refuse data before the Collector itself runs out of memory. Restart Beanie so it picks up `.env`, place an order, and then look in Tempo:

```bash
curl -s "localhost:3200/api/search?tags=service.name%3Dgateway&limit=5" | python3 -m json.tool | head -30
```

Open the trace by id (`/api/traces/<traceID>`) and count the services in it. The structure is a tree: the gateway's server span has a child span for each outgoing call, and so on down.

> [!NOTE]
> **Think** Why does the application send to a Collector and not straight to Tempo? Name two things you can do in the Collector without touching or redeploying five services (batching, retries, sampling, filtering, adding attributes, sending the same data to two back ends).

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 4 - Join them (provided)

Grafana's data sources are already provisioned: read `grafana/provisioning/datasources/loki.yml` and `tempo.yml`. In **Loki** a *derived field* turns the `trace_id` in a log line into a link to Tempo. In **Tempo**, *trace to logs* does the opposite. Open Explore in Grafana (http://localhost:3000, `admin` / `beanie-lab`), run `{service="gateway"}`, click a log line and use **View trace**; then from the trace use **Logs for this span**.

Note that Grafana expands `${...}` in provisioning files, so a literal `${__value.raw}` is written `$${__value.raw}`.

> [!NOTE]
> **Predict** The join works because both sides contain the same value. Where does Beanie get the `trace_id` it prints, and what would the logs show for a request that arrived without any tracing configured?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 5 - The slow order

Make payments slow, then place an order:

```bash
docker compose -f compose.beanie.yaml -f compose.grafana.yaml -f compose.observability.yaml exec payments python -c \
  "import urllib.request as u;u.urlopen(u.Request('http://127.0.0.1:8003/chaos',b'{\"latency_ms\":3000}',{'Content-Type':'application/json'},method='PUT')).read()"
time curl -s -X POST localhost:8000/api/orders -H 'Content-Type: application/json' \
  -d '{"customer": "Slow", "items": [{"item_id": "flat-white", "quantity": 1}]}'
```

Do the 3 a.m. investigation with only Grafana: find the slow trace by duration (Tempo search, `minDuration`), open it, read the waterfall, and name the slowest span and its service. Click through to the logs of that span. Then set the latency back to 0.

> [!NOTE]
> **Think** With metrics alone you would see "orders latency is up" on a dashboard. What would you not have known: which request, which downstream, and what the payment service logged while it waited?

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Part 6 - Prove it

<p align="center"><img src="assets/gifs/verify.gif?v=1abcc1f6" width="640" alt="Terminal recording: verify.sh ending with ALL CHECKS PASSED 19 of 19"></p>

```bash
./verify.sh
```

It reads Loki, Tempo and Grafana through their APIs. It places an order and follows its `trace_id` across services, finds the trace by the same id in Tempo, tests your derived-field regex against a real log line, checks the provisioned data sources and links, then slows payments down and checks that the slow span is found in the right service. It takes about 6 minutes. **Wait a minute after starting the stack before you run it**: the gateway only writes logs once it has seen traffic, and Loki needs to have them. Fix what is red and run it again until it ends with **ALL CHECKS PASSED**.

> [!TIP]
> **Stuck?** No labels in Loki: Alloy cannot read the Docker socket, or the filter matches no container (look at Alloy's logs). `level` missing: `stage.labels` runs after `stage.json`. No traces: `.env` was changed after Beanie started (recreate the containers), or the Collector's receiver is on the wrong port. Traces in the Collector logs but not in Tempo: the exporter endpoint. The derived field does nothing: the regular expression must match the JSON text exactly. Look at a real line in Explore (Beanie writes `"trace_id": "..."`, with a space after the colon) and test your expression against it. Tempo `permission denied` on `/var/tempo`: the lab runs it as root for the volume.

<p align="center"><img src="assets/divider.svg" alt="" width="100%"></p>

## Level up (optional)

- Add a `spanmetrics` connector to the Collector and get request-rate metrics out of the traces, into Prometheus.
- Add tail-based sampling: keep every slow or failed trace and 10% of the rest. What do you lose by sampling at the application instead?
- Write a LogQL metric query, `sum by (service) (rate({service=~".+"} | json | level="error" [5m]))`, and put it on a dashboard next to the request rate.
- Put the `trace_id` in the HTTP response header of the gateway. What does the customer's support ticket look like now?

<!-- teardown:start (generated by labs.py, do not edit) -->
## Tear down (mandatory)

<p align="center"><img src="assets/gifs/teardown.gif?v=d54e9515" width="640" alt="Terminal recording: teardown.sh then verify-teardown.sh ending with TEARDOWN VERIFIED 5 of 5"></p>

Resources left behind cost money, keep doors open and pollute the next lab. Removing what you created is part of the job, so it is part of the submission: **you must prove it is gone**.

Do this **last**, after you have pasted your `verify` output into `SUBMISSION.md` (once you tear down, the lab can no longer be verified).

1. Run `./teardown.sh`. It removes the containers, networks and volumes of the lab, the local image and the cloned Beanie source.

Then run the proof:

```bash
./verify-teardown.sh
```

It prints a list of checks and must end with **TEARDOWN VERIFIED**. If it reports leftovers, remove them and run it again. Paste the full output in your submission.
<!-- teardown:end -->

<!-- submission:start (generated by labs.py, do not edit) -->
## 📬 Submission

Answer the questions in `SUBMISSION.md` in **your fork** (paste output in code blocks where asked), push, then submit the **URL of your fork**.

**Files to commit**

- `compose.observability.yaml`: Loki, Tempo, the OpenTelemetry Collector and Alloy (provided, keep it in your fork)
- `alloy/config.alloy`, `otel/collector.yaml`, `.env`
- `grafana/provisioning/datasources/loki.yml` and `tempo.yml` (provided, keep them in your fork)

**Questions to answer**

1. Paste your Alloy configuration. In your own words, trace one log line from a container to Loki: which component discovers the container, which reads the log, which parses the JSON, which writes? Which fields became labels and which stayed in the line, and why must `request_id` NOT be a label?
2. Place one order and paste the LogQL query that shows every log line of that order across the services, and the services it touched. How did you get the `trace_id`, and what is the difference between a `request_id` and a `trace_id`?
3. Paste your Collector pipeline (receivers, processors, exporters). Why does the application send to a Collector and not straight to Tempo? Name two things the Collector can do that the app cannot.
4. Slow payments down (`latency_ms` 3000) and place an order. Paste the trace id, the duration of the trace and the name and duration of the slowest span. How would you have found this with metrics alone, and what would you have missed?
5. Paste the configuration that lets you jump from a log line to its trace in Grafana. Which field joins the two worlds, and where does Beanie put it?
6. Logs, metrics, traces: for each of these three questions say which signal you start with, and why: "is it broken?", "where is it broken?", "why is this one request slow?".
7. Paste the output of `./verify.sh`. It must end with **ALL CHECKS PASSED**.
8. **Tear down.** Paste the output of `./verify-teardown.sh`. It must end with **TEARDOWN VERIFIED**.
<!-- submission:end -->
