**Welcome to the k6 Extension Registry wiki!**

*Various reports on the availability of [Grafana k6 extensions](https://grafana.com/docs/k6/latest/extensions/) can be found here.*

The content of the wiki is generated automatically, so it is consistent with the state of the [current registry](https://registry.k6.io/registry.json). Use the sidebar on the right to navigate between the reports. The [k6 Extension Registry Service UI](https://registry.k6.io/ui/) can be used for interactive API queries.

The following table lists all registered k6 extensions.

Repository | Description | Tier
-----------|-------------|-------------
[grafana/xk6-dns](https://github.com/grafana/xk6-dns) | DNS resolution and lookups in your tests | official
[grafana/xk6-faker](https://github.com/grafana/xk6-faker) | Generate fake data in your tests | official
[grafana/xk6-icmp](https://github.com/grafana/xk6-icmp) | ICMP protocol support for k6 | official
[grafana/xk6-mqtt](https://github.com/grafana/xk6-mqtt) | MQTT protocol support for k6 | official
[grafana/xk6-redis](https://github.com/grafana/xk6-redis) | Extension for Redis database | official
[grafana/xk6-sql](https://github.com/grafana/xk6-sql) | Load-test SQL Servers | official
[grafana/xk6-sql-driver-mysql](https://github.com/grafana/xk6-sql-driver-mysql) | xk6-sql driver extension for MySQL database support | official
[grafana/xk6-sql-driver-postgres](https://github.com/grafana/xk6-sql-driver-postgres) | xk6-sql driver extension for Postgres database support | official
[grafana/xk6-ssh](https://github.com/grafana/xk6-ssh) | Use SSH connections in your tests | official
[grafana/xk6-client-prometheus-remote](https://github.com/grafana/xk6-client-prometheus-remote) | Test Prometheus Remote Write-compatible endpoints | community
[grafana/xk6-client-tracing](https://github.com/grafana/xk6-client-tracing) | This extension provides k6 with the required functionality required to load test distributed tracing backends. | community
[grafana/xk6-disruptor](https://github.com/grafana/xk6-disruptor) | Add fault injection capabilities to k6, following the chaos engineering principles. | community
[mostafa/xk6-kafka](https://github.com/mostafa/xk6-kafka) | Load test Apache Kafka. Includes support for Avro messages. | community
[grafana/xk6-kubernetes](https://github.com/grafana/xk6-kubernetes) | A k6 extension for interacting with Kubernetes clusters while testing. | community
[grafana/xk6-loki](https://github.com/grafana/xk6-loki) | Test Grafana Loki log ingestion endpoints | community
[grafana/xk6-sql-driver-azuresql](https://github.com/grafana/xk6-sql-driver-azuresql) | xk6-sql driver extension for Microsoft Azure SQL database support | community
[grafana/xk6-sql-driver-clickhouse](https://github.com/grafana/xk6-sql-driver-clickhouse) | xk6-sql driver extension for ClickHouse database support | community
[grafana/xk6-sql-driver-sqlserver](https://github.com/grafana/xk6-sql-driver-sqlserver) | xk6-sql driver extension for Microsoft SQL Server database support | community
[phymbert/xk6-sse](https://github.com/phymbert/xk6-sse) | Server Sent Event | community
[grafana/xk6-tls](https://github.com/grafana/xk6-tls) | TLS certificates validation and inspection | community
[Tango-Tango/xk6-msgpack](https://github.com/Tango-Tango/xk6-msgpack) | k6 MessagePack extension | community


The list can be downloaded in [JSON format](https://registry.k6.io/registry.json) using the command below.

```bash
curl 'https://registry.k6.io/registry.json'
```

> [!WARNING]
> Do not modify the wiki manually!
> The entire wiki is generated automatically, so changes will be overwritten!