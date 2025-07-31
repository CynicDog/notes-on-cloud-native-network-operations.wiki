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

## YAML Configuration Style and Attribute Naming in Fluent Bit

This section explains how Fluent Bit bridges the stylistic gap between its traditional snake\_case configuration keys and Kubernetes’ camelCase conventions. When writing configurations in Kubernetes YAML files, Fluent Bit supports both styles—so `log_level` and `logLevel` are interpreted as the same setting. This dual-style support avoids confusion and helps maintain readability whether you're configuring Fluent Bit directly or embedding it inside a Kubernetes manifest.

Here's an example YAML-based pipeline using environment variables and two dummy inputs:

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
```

> This YAML config defines a Fluent Bit pipeline using snake\_case keys while still remaining compatible with Kubernetes' expectations. Two dummy inputs simulate log events and send them to stdout. The use of `${flush_interval}` shows how environment variables can be injected into the configuration, and the pipeline format enables grouping inputs and outputs for readability and structure.

## Using Multiple Output Channels in Fluent Bit YAML Configuration

This section introduces how Fluent Bit supports **multiple output channels**, allowing logs to be routed to several destinations in parallel. This is useful when, for example, you want logs to go to both a centralized storage (like Elasticsearch or Datadog) and to standard output for immediate inspection. Each output uses a `match` rule, typically based on the tag, to determine which logs it should process.

Here's an extended YAML configuration showing two outputs:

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

> This configuration routes all logs to two separate `stdout` outputs. The first uses Fluent Bit’s default internal format, while the second formats the logs as JSON with ISO 8601 timestamps. This demonstrates how multiple outputs can be used simultaneously to target different formats, destinations, or downstream systems, depending on your operational needs.
