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
