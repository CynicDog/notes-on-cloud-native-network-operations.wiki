Docker-native Interpretation on Logs and Telemetry by [Phil Wilkins](https://github.com/mp3monster). 

<img alt="image" src="https://github.com/user-attachments/assets/8133102a-7dbf-46d4-a304-6b8a3fd1c2f8" />

## Defining a Fluent Bit Pipeline with CLI and Running in Docker

This section demonstrates how to define a basic Fluent Bit monitoring pipeline entirely through command-line arguments. It uses the `dummy` input plugin to simulate log data and the `stdout` output plugin to display results, showing how inputs, tags, and outputs can be wired together without a config file—useful for quick testing or embedding in Kubernetes pod specs.

To run the same pipeline in Docker:

```bash
docker run --rm fluent/fluent-bit:latest \
  -q \
  -i dummy -t dummy1 -p dummy="{\"hello\":\"my world\"}" \
  -i dummy -t dummy2 -p dummy="{\"more\":\"stuff\"}" \
  -o stdout -m '*'
```

> This command runs Fluent Bit in a container with two dummy inputs generating fake JSON logs (`{"hello":"my world"}` and `{"more":"stuff"}`), and outputs them to the console using the `stdout` plugin. It's a quick way to test Fluent Bit's pipeline behavior without needing configuration files.

## YAML Pipelines, Attribute Naming, and Multiple Outputs in Fluent Bit

This section explores Fluent Bit's YAML-based configuration style, which modernizes and simplifies how you define inputs, outputs, and service-level settings. Fluent Bit traditionally uses `snake_case` for attribute names, while Kubernetes prefers `camelCase`. Fluent Bit supports both styles for compatibility—so `log_level` and `logLevel` are treated as the same. In practice, you'll use `snake_case` inside Fluent Bit YAML files, and `camelCase` when embedding configurations in Kubernetes manifests.

Beyond style, the YAML schema introduces a flexible `pipeline` structure that groups inputs and outputs, making complex configurations easier to read and manage. It also supports **multiple output channels**, enabling logs to be routed to several destinations at once—for example, printing to the console and exporting in JSON simultaneously.

Here’s a full YAML config demonstrating these features:

```yaml
env:
  flush_interval: 1

service:
  flush: ${flush_interval}
  log_level: info

pipeline:
  inputs:
    - name: dummy
      dummy: '{ "hello": "my world" }'
      tag: dummy1

    - name: dummy
      dummy: '{ "more": "stuff" }'
      tag: dummy2

  outputs:
    - name: stdout
      match: "*"

    - name: stdout
      match: "*"
      format: json
      json_date_format: iso8601
```

> This YAML configuration defines a Fluent Bit pipeline that uses snake\_case keys, simulates two dummy inputs, and routes logs to two different outputs: the default internal format and JSON with ISO 8601 timestamps. It demonstrates variable injection (`${flush_interval}`) and multiple outputs—useful for testing, debugging, or sending logs to different consumers simultaneously.

To run this configuration with Fluent Bit in Docker:

```bash
docker run --rm \
  -v $(pwd)/fluentbit-pipeline.yaml:/fluent-bit/etc/fluent-bit.yaml \
  fluent/fluent-bit:latest \
  --config=/fluent-bit/etc/fluent-bit.yaml
```

> This command mounts your custom YAML config file into the container and runs Fluent Bit with it. You’ll see log output every second from both dummy sources, in two formats, illustrating how Fluent Bit processes and routes events in parallel.

## Configuring Fluent Bit with File Inclusions and Running in Docker

When Fluent Bit configurations grow complex, breaking them into smaller files and combining them with `@include` directives improves manageability. The `@include` directive performs a root-level text substitution, so indentation and declaration order matter (variables must be declared before use).

For example, you might have a main config file `hello-world-includes.conf`:

```conf
@include hello-world-input.conf
@include hello-world-output.conf
```

With the included files containing these configurations:

**`hello-world-input.conf`**

```ini
[INPUT]
    Name        dummy
    Tag         dummy1
    Dummy       {"hello":"my world"}

[INPUT]
    Name        dummy
    Tag         dummy2
    Dummy       {"more":"stuff"}
```

**`hello-world-output.conf`**

```ini
[OUTPUT]
    Name        stdout
    Match       *
```

You can run Fluent Bit using this combined configuration in Docker by mounting your config directory and specifying the main file:

```bash
docker run --rm \
  -v $(pwd)/conf/:/fluent-bit/etc/ \
  fluent/fluent-bit:latest \
  -c /fluent-bit/etc/hello-world-includes.conf
```

> This command runs Fluent Bit inside a container, loading the main config file that includes other partial configs. It replicates the behavior of a single large config while keeping files modular and easier to maintain.

## Using Environment Variables in Fluent Bit Configurations and Running in Docker

Fluent Bit supports referencing environment variables inside its configuration files to make setups more dynamic and portable across environments.

For example, you might want to change the log **tag** based on an environment variable instead of hardcoding it—allowing you to reuse the same config in development, staging, and production with different tags.

### 1. Defining and Using an Environment Variable in Fluent Bit Config

Create a config file `hello-world-variable.conf` with this content:

```conf
[INPUT]
    Name        dummy
    Tag         ${myTag}
    Dummy       {"hello": "my world"}

[OUTPUT]
    Name        stdout
    Match       *
```

Here, `${myTag}` will be replaced with the value of the environment variable `myTag` at Fluent Bit startup.

Set the environment variable and run Fluent Bit with the config:

```bash
docker run --rm \
  -e myTag=my-dummy-tag \
  -v .\hello-world-variable.conf:/fluent-bit/etc/variable.conf \
  fluent/fluent-bit:latest \
  --config=/fluent-bit/etc/variable.conf
```

> This command passes the environment variable `myTag=my-dummy-tag` into the container, which Fluent Bit references in the config. The output logs will be tagged with `my-dummy-tag` instead of a hardcoded value.

### 2. Using `@set` to Define or Override Environment Variables Inside Config

You can also set or override env vars inside the config file itself using the `@set` directive.

Example: copy `hello-world-variable.conf` to `hello-world-variable2.conf` and add this as the first line:

```conf
@set myTag=my-dummy-tag

[INPUT]
    Name        dummy
    Tag         ${myTag}
    Dummy       {"hello": "my world"}

[OUTPUT]
    Name        stdout
    Match       *
```

Run this config without setting `myTag` via Docker env:

```bash
docker run --rm \
  -v $(pwd)/conf/:/fluent-bit/etc/ \
  fluent/fluent-bit:latest \
  -c /fluent-bit/etc/hello-world-variable2.conf
```
> The `@set` overrides any OS-level environment variable and sets `myTag` to `NotTesting`, so the logs will be tagged accordingly.

## Health Checks in Fluent Bit

### Why Health Checks Matter

Many teams mistakenly treat "no logs" as a sign that everything is fine. But in reality, it may mean your logging agent (like Fluent Bit) has silently crashed or is stuck. Health checks help catch these silent failures by externally verifying that Fluent Bit is still up and processing events correctly.

To expose health status via HTTP, you must enable Fluent Bit’s internal web server in the `[SERVICE]` section:

```conf
[SERVICE]
    flush                    1
    log_level                info
    http_server              on
    http_port                2020
    health_check             on
    hc_errors_count          10
    hc_retry_failure_count   10
    hc_period                60
```

> This configuration exposes a `/api/v1/health` endpoint on port `2020`. If Fluent Bit sees more than 10 output errors or retry failures within a 60-second window, it reports itself as unhealthy.

To run Fluent Bit in Docker with the health check enabled and the web port exposed:

```bash
docker run --rm \
  -p 2020:2020 \
  -v $(pwd)/hello-world-server.conf:/fluent-bit/etc/fluent-bit.conf \
  fluent/fluent-bit:latest \
  -c /fluent-bit/etc/fluent-bit.conf
```

> This binds port `2020` from the container to your host, so you (or monitoring tools) can check health status using `curl` or HTTP probes externally.

You can test the health check locally with:

```bash
curl http://localhost:2020/api/v1/health
```

### Other HTTP Server Endpoints

Once the web server is enabled (`http_server on`), Fluent Bit exposes several useful endpoints under `/api/v1/`:

| Endpoint                     | Purpose                                        | Example                                                       |
| ---------------------------- | ---------------------------------------------- | ------------------------------------------------------------- |
| `/health`                    | Reports overall health status                  | `curl http://localhost:2020/api/v1/health`                    |
| `/metrics`                   | Exposes internal metrics (counters, etc.)      | `curl http://localhost:2020/api/v1/metrics`                   |
| `/metrics?format=prometheus` | Prometheus-formatted metrics                   | `curl http://localhost:2020/api/v1/metrics?format=prometheus` |
| `/config`                    | Dumps the full parsed configuration            | `curl http://localhost:2020/api/v1/config`                    |
| `/plugins`                   | Lists loaded input/output/filter plugins       | `curl http://localhost:2020/api/v1/plugins`                   |
| `/pipeline/inputs`           | Shows real-time state of input plugins (v2.1+) | `curl http://localhost:2020/api/v1/pipeline/inputs`           |

These APIs provide insights into Fluent Bit’s runtime behavior, which can be valuable for diagnostics, debugging, and monitoring integrations (e.g., Prometheus, Grafana, custom dashboards).