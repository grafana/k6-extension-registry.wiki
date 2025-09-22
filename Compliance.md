Compliance check results for all registered extensions.

### Checkers

Compliance with the requirements expected of k6 extensions is checked by various compliance checkers. The result of the checks is compliance as a percentage value (`0-100`). This value is created as a weighted, normalized value of the scores of each checker. A compliance grade is created from the percentage value (`A`-`F`, `A` is the best).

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
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-client-prometheus-remote/grade.svg) [grafana/xk6-client-prometheus-remote](https://github.com/grafana/xk6-client-prometheus-remote) | smoke types   | Test Prometheus Remote Write-compatible endpoints
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-faker/grade.svg) [grafana/xk6-faker](https://github.com/grafana/xk6-faker) |  🎉  | Generate fake data in your tests
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-loki/grade.svg) [grafana/xk6-loki](https://github.com/grafana/xk6-loki) | replace smoke types codeowners   | Test Grafana Loki log ingestion endpoints
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-sql/grade.svg) [grafana/xk6-sql](https://github.com/grafana/xk6-sql) |  🎉  | Load-test SQL Servers
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-sql-driver-mysql/grade.svg) [grafana/xk6-sql-driver-mysql](https://github.com/grafana/xk6-sql-driver-mysql) |  🎉  | xk6-sql driver extension for MySQL database support
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-sql-driver-postgres/grade.svg) [grafana/xk6-sql-driver-postgres](https://github.com/grafana/xk6-sql-driver-postgres) |  🎉  | xk6-sql driver extension for Postgres database support
![grade B](https://registry.k6.io/module/github.com/grafana/xk6-ssh/grade.svg) [grafana/xk6-ssh](https://github.com/grafana/xk6-ssh) | types   | Use SSH connections in your tests
![grade C](https://registry.k6.io/module/github.com/mostafa/xk6-kafka/grade.svg) [mostafa/xk6-kafka](https://github.com/mostafa/xk6-kafka) | smoke examples   | Load test Apache Kafka. Includes support for Avro messages.
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-sql-driver-azuresql/grade.svg) [grafana/xk6-sql-driver-azuresql](https://github.com/grafana/xk6-sql-driver-azuresql) |  🎉  | xk6-sql driver extension for Microsoft Azure SQL database support
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-sql-driver-clickhouse/grade.svg) [grafana/xk6-sql-driver-clickhouse](https://github.com/grafana/xk6-sql-driver-clickhouse) |  🎉  | xk6-sql driver extension for ClickHouse database support
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-sql-driver-sqlserver/grade.svg) [grafana/xk6-sql-driver-sqlserver](https://github.com/grafana/xk6-sql-driver-sqlserver) |  🎉  | xk6-sql driver extension for Microsoft SQL Server database support
![grade C](https://registry.k6.io/module/github.com/phymbert/xk6-sse/grade.svg) [phymbert/xk6-sse](https://github.com/phymbert/xk6-sse) | smoke types   | Server Sent Event


The **issues** column contains the IDs of the failed checkers.