Docker-native Interpretation on Logs and Telemetry by [Phil Wilkins](https://github.com/mp3monster). 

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
````

You can run Fluent Bit using this combined configuration in Docker by mounting your config directory and specifying the main file:

```bash
docker run --rm \
  -v $(pwd)/conf/:/fluent-bit/etc/ \
  fluent/fluent-bit:latest \
  -c /fluent-bit/etc/hello-world-includes.conf
```

> This command runs Fluent Bit inside a container, loading the main config file that includes other partial configs. It replicates the behavior of a single large config while keeping files modular and easier to maintain.

### Creating Dynamic Configurations by Swapping Included Files

You can create environment-specific configs by swapping included files without changing the main config. For example, maintain two versions of a CPU input config (`Linux-cpu.conf` and `noLinux-cpu.conf`) and link or copy the appropriate one as `cpu.conf`:

```bash
# On Linux:
ln -sf Linux-cpu.conf cpu.conf

# On non-Linux:
cp noLinux-cpu.conf cpu.conf
```

Then your main config includes:

```conf
@include cpu.conf
```

Run Fluent Bit with:

```bash
docker run --rm \
  -v $(pwd)/conf/:/fluent-bit/etc/ \
  fluent/fluent-bit:latest \
  -c /fluent-bit/etc/hello-world-includes.conf
```

> Swapping `cpu.conf` changes behavior dynamically based on the deployment environment without modifying the core configuration.

### Testing Stub Inclusions and Dynamic Behavior

To simulate dynamic inclusion, create `hello-world-includes2.conf` by copying the original and adding:

```conf
@include dynamic.conf
```

Prepare an empty `stub.conf` (for Windows) and:

```bash
# Linux:
ln -sf stub.conf dynamic.conf
```

Run Fluent Bit with:

```bash
docker run --rm \
  -v $(pwd)/conf/:/fluent-bit/etc/ \
  fluent/fluent-bit:latest \
  -c /fluent-bit/etc/hello-world-includes2.conf
```

Initially, logs match the original. Now replace `dynamic.conf` with a version that adds an extra dummy input producing tagged output (e.g., `tag stubby`). Rerun the same command to see additional logs without changing your main config.

> This method demonstrates how you can toggle or extend Fluent Bit’s behavior through included config files, ideal for managing environment-specific or conditional monitoring setups.

### Important Note

Avoid using wildcards like `@include FBInclusion*.conf` because the inclusion order is not guaranteed, potentially causing unpredictable configuration behavior.

