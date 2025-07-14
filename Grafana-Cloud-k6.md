The following table lists the k6 extensions that can be used in [Grafana Cloud k6](https://grafana.com/products/cloud/k6/).

Name | Description
-----|------------
[xk6-client-prometheus-remote](https://github.com/grafana/xk6-client-prometheus-remote) | Test Prometheus Remote Write-compatible endpoints
[xk6-faker](https://github.com/grafana/xk6-faker) | Generate fake data in your tests
[xk6-loki](https://github.com/grafana/xk6-loki) | Test Grafana Loki log ingestion endpoints
[xk6-sql](https://github.com/grafana/xk6-sql) | Load-test SQL Servers
[xk6-sql-driver-azuresql](https://github.com/grafana/xk6-sql-driver-azuresql) | xk6-sql driver extension for Microsoft Azure SQL database support
[xk6-sql-driver-clickhouse](https://github.com/grafana/xk6-sql-driver-clickhouse) | xk6-sql driver extension for ClickHouse database support
[xk6-sql-driver-mysql](https://github.com/grafana/xk6-sql-driver-mysql) | xk6-sql driver extension for MySQL database support
[xk6-sql-driver-postgres](https://github.com/grafana/xk6-sql-driver-postgres) | xk6-sql driver extension for Postgres database support
[xk6-sql-driver-sqlserver](https://github.com/grafana/xk6-sql-driver-sqlserver) | xk6-sql driver extension for Microsoft SQL Server database support
[xk6-sql-driver-ramsql](https://github.com/grafana/xk6-sql-driver-ramsql) | xk6-sql driver extension for RamSQL database support
[xk6-ssh](https://github.com/grafana/xk6-ssh) | Use SSH connections in your tests


The list can be downloaded in [JSON format](https://registry.k6.io/product/cloud.json) using the command below.

```bash
curl https://registry.k6.io/product/cloud.json
```