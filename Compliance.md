Compliance check results for all registered extensions.

### Checkers

Compliance with the requirements expected of k6 extensions is checked by various checkers.

  - `module` - checks if there is a valid `go.mod`
  - `replace` - checks if there is no `replace` directive in `go.mod`
  - `readme` - checks if there is a readme file
  - `examples` - checks if there are files in the `examples` directory
  - `license` - checks whether there is a suitable OSS license
  - `git` - checks if the directory is git workdir
  - `versions` - checks for semantic versioning git tags
  - `build` - checks if the latest k6 version can be built with the extension
  - `smoke` - checks if the smoke test script exists and runs successfully (`smoke.js`, `smoke.ts`, `smoke.test.js` or `smoke.test.ts` in the `test`,`tests`, `examples` or the base directory)
  - `types` - checks if the TypeScript API declaration file exists (`index.d.ts` in the `docs`, `api-docs` or the base directory)
  - `codeowners` - checks if there is a CODEOWNERS file (for official extensions) (in the `.github` or `docs` or in the base directory)


Repository | Issues | Description
-----------|--------|-------------
[grafana/xk6-dns](https://github.com/grafana/xk6-dns) | security vulnerability module versions build   | DNS resolution and lookups in your tests
[grafana/xk6-faker](https://github.com/grafana/xk6-faker) | security vulnerability module versions build   | Generate fake data in your tests
[grafana/xk6-icmp](https://github.com/grafana/xk6-icmp) |  🎉  | ICMP protocol support for k6
[grafana/xk6-mqtt](https://github.com/grafana/xk6-mqtt) | security vulnerability module versions build   | MQTT protocol support for k6
[grafana/xk6-sql](https://github.com/grafana/xk6-sql) | security vulnerability module versions build   | Load-test SQL Servers
[grafana/xk6-sql-driver-mysql](https://github.com/grafana/xk6-sql-driver-mysql) | security vulnerability module versions build   | xk6-sql driver extension for MySQL database support
[grafana/xk6-sql-driver-postgres](https://github.com/grafana/xk6-sql-driver-postgres) | security vulnerability module versions build   | xk6-sql driver extension for Postgres database support
[grafana/xk6-ssh](https://github.com/grafana/xk6-ssh) | security vulnerability module versions build   | Use SSH connections in your tests
[grafana/xk6-client-prometheus-remote](https://github.com/grafana/xk6-client-prometheus-remote) | security vulnerability module versions build   | Test Prometheus Remote Write-compatible endpoints
[grafana/xk6-client-tracing](https://github.com/grafana/xk6-client-tracing) | security vulnerability   | This extension provides k6 with the required functionality required to load test distributed tracing backends.
[grafana/xk6-disruptor](https://github.com/grafana/xk6-disruptor) | security   | Add fault injection capabilities to k6, following the chaos engineering principles.
[mostafa/xk6-kafka](https://github.com/mostafa/xk6-kafka) | security vulnerability module versions build   | Load test Apache Kafka. Includes support for Avro messages.
[grafana/xk6-kubernetes](https://github.com/grafana/xk6-kubernetes) |  🎉  | A k6 extension for interacting with Kubernetes clusters while testing.
[grafana/xk6-loki](https://github.com/grafana/xk6-loki) | security vulnerability module versions build   | Test Grafana Loki log ingestion endpoints
[grafana/xk6-sql-driver-azuresql](https://github.com/grafana/xk6-sql-driver-azuresql) | security vulnerability module versions build   | xk6-sql driver extension for Microsoft Azure SQL database support
[grafana/xk6-sql-driver-clickhouse](https://github.com/grafana/xk6-sql-driver-clickhouse) | security vulnerability module versions build   | xk6-sql driver extension for ClickHouse database support
[grafana/xk6-sql-driver-sqlserver](https://github.com/grafana/xk6-sql-driver-sqlserver) | security vulnerability module versions build   | xk6-sql driver extension for Microsoft SQL Server database support
[phymbert/xk6-sse](https://github.com/phymbert/xk6-sse) | security vulnerability module versions build   | Server Sent Event


The **issues** column contains the IDs of the failed checkers.