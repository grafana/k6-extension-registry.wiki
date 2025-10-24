Objective and Key Results for **official k6 extensions** based on the contents of the k6 extension registry.


## Objective

Official extensions must pass all compliance checks.

## Key Results

### Pass all checks: 0 / 11 (0%)



The following extensions have compliance issues.

Name | Issues | Description
-----|--------|------------
[xk6-client-prometheus-remote](https://github.com/grafana/xk6-client-prometheus-remote) | security vulnerability module versions build  | Test Prometheus Remote Write-compatible endpoints
[xk6-dns](https://github.com/grafana/xk6-dns) | security vulnerability module versions build  | DNS resolution and lookups in your tests
[xk6-faker](https://github.com/grafana/xk6-faker) | security vulnerability module versions build  | Generate fake data in your tests
[xk6-icmp](https://github.com/grafana/xk6-icmp) | security vulnerability module versions build  | ICMP protocol support for k6
[xk6-loki](https://github.com/grafana/xk6-loki) | security vulnerability module versions build  | Test Grafana Loki log ingestion endpoints
[xk6-mqtt](https://github.com/grafana/xk6-mqtt) | security vulnerability module versions build  | MQTT protocol support for k6
[xk6-sql](https://github.com/grafana/xk6-sql) | security vulnerability module versions build  | Load-test SQL Servers
[xk6-sql-driver-mysql](https://github.com/grafana/xk6-sql-driver-mysql) | security vulnerability module versions build  | xk6-sql driver extension for MySQL database support
[xk6-sql-driver-postgres](https://github.com/grafana/xk6-sql-driver-postgres) | security vulnerability module versions build  | xk6-sql driver extension for Postgres database support
[xk6-ssh](https://github.com/grafana/xk6-ssh) | security vulnerability module versions build  | Use SSH connections in your tests


**Explanation of compliance checks:**
  - `module` - checks if there is a valid `go.mod`
  - `versions` - checks for semantic versioning git tags
  - `build` - checks if the latest k6 version can be built with the extension

