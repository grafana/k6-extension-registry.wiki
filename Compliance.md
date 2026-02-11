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


Repository | Description | Version | Issues
-----------|-------------|---------|--------
[grafana/xk6-client-prometheus-remote](https://github.com/grafana/xk6-client-prometheus-remote) | Test Prometheus Remote Write-compatible endpoints | v0.3.2 | security vulnerability  
[grafana/xk6-client-tracing](https://github.com/grafana/xk6-client-tracing) | This extension provides k6 with the required functionality required to load test distributed tracing backends. | v0.0.9 | security vulnerability  
[grafana/xk6-disruptor](https://github.com/grafana/xk6-disruptor) | Add fault injection capabilities to k6, following the chaos engineering principles. | v0.3.17 | security vulnerability  
[grafana/xk6-dns](https://github.com/grafana/xk6-dns) | DNS resolution and lookups in your tests | v1.0.0 | vulnerability  
&nbsp; | &nbsp; | v1.0.1 | vulnerability  
[grafana/xk6-faker](https://github.com/grafana/xk6-faker) | Generate fake data in your tests | v0.4.0 | security vulnerability  
&nbsp; | &nbsp; | v0.4.1 | security vulnerability  
&nbsp; | &nbsp; | v0.4.2 | security vulnerability  
&nbsp; | &nbsp; | v0.4.3 | security vulnerability  
&nbsp; | &nbsp; | v0.4.4 | vulnerability  
[grafana/xk6-icmp](https://github.com/grafana/xk6-icmp) | ICMP protocol support for k6 | v0.1.0 | vulnerability  
&nbsp; | &nbsp; | v0.2.0 | vulnerability  
[grafana/xk6-kubernetes](https://github.com/grafana/xk6-kubernetes) | A k6 extension for interacting with Kubernetes clusters while testing. | v0.10.3 | vulnerability  
[grafana/xk6-loki](https://github.com/grafana/xk6-loki) | Test Grafana Loki log ingestion endpoints | v1.0.0 | security vulnerability  
&nbsp; | &nbsp; | v1.0.1 | security vulnerability  
[grafana/xk6-mqtt](https://github.com/grafana/xk6-mqtt) | MQTT protocol support for k6 | v0.1.1 | vulnerability  
&nbsp; | &nbsp; | v0.2.0 | vulnerability  
[grafana/xk6-redis](https://github.com/grafana/xk6-redis) | Extension for Redis database | v0.3.6 | vulnerability  
[grafana/xk6-sql](https://github.com/grafana/xk6-sql) | Load-test SQL Servers | v1.0.0 | vulnerability  
&nbsp; | &nbsp; | v1.0.1 | vulnerability  
&nbsp; | &nbsp; | v1.0.2 | vulnerability  
&nbsp; | &nbsp; | v1.0.3 | vulnerability  
&nbsp; | &nbsp; | v1.0.4 | vulnerability  
&nbsp; | &nbsp; | v1.0.5 | vulnerability  
[grafana/xk6-sql-driver-azuresql](https://github.com/grafana/xk6-sql-driver-azuresql) | xk6-sql driver extension for Microsoft Azure SQL database support | v0.1.0 | vulnerability build  
&nbsp; | &nbsp; | v0.1.1 | vulnerability build  
[grafana/xk6-sql-driver-clickhouse](https://github.com/grafana/xk6-sql-driver-clickhouse) | xk6-sql driver extension for ClickHouse database support | v0.1.0 | vulnerability build  
&nbsp; | &nbsp; | v0.1.1 | vulnerability build  
[grafana/xk6-sql-driver-mysql](https://github.com/grafana/xk6-sql-driver-mysql) | xk6-sql driver extension for MySQL database support | v0.1.0 | vulnerability build  
&nbsp; | &nbsp; | v0.2.0 | vulnerability build  
&nbsp; | &nbsp; | v0.2.1 | vulnerability build  
[grafana/xk6-sql-driver-postgres](https://github.com/grafana/xk6-sql-driver-postgres) | xk6-sql driver extension for Postgres database support | v0.1.0 | vulnerability build  
&nbsp; | &nbsp; | v0.1.1 | vulnerability build  
[grafana/xk6-sql-driver-sqlserver](https://github.com/grafana/xk6-sql-driver-sqlserver) | xk6-sql driver extension for Microsoft SQL Server database support | v0.1.0 | vulnerability build  
&nbsp; | &nbsp; | v0.1.1 | vulnerability build  
[grafana/xk6-ssh](https://github.com/grafana/xk6-ssh) | Use SSH connections in your tests | v0.1.0 | vulnerability  
&nbsp; | &nbsp; | v0.1.1 | vulnerability  
&nbsp; | &nbsp; | v0.1.2 | vulnerability  
&nbsp; | &nbsp; | v0.1.3 | vulnerability  
[grafana/xk6-tls](https://github.com/grafana/xk6-tls) | TLS certificates validation and inspection | v0.1.0 | security vulnerability  
[mostafa/xk6-kafka](https://github.com/mostafa/xk6-kafka) | Load test Apache Kafka. Includes support for Avro messages. | v1.0.0 | security vulnerability  
[phymbert/xk6-sse](https://github.com/phymbert/xk6-sse) | Server Sent Event | v0.1.10 | vulnerability  
&nbsp; | &nbsp; | v0.1.11 | vulnerability  
[Tango-Tango/xk6-msgpack](https://github.com/Tango-Tango/xk6-msgpack) | k6 MessagePack extension | v0.0.3 | vulnerability  

The **issues** column contains the IDs of the failed checkers.