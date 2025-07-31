Notes on Logs and Telemetry by [Phil Wilkins](https://github.com/mp3monster). 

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

