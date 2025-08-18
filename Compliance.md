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
![grade C](https://registry.k6.io/module/github.com/GhMartingit/xk6-mongo/grade.svg) [GhMartingit/xk6-mongo](https://github.com/GhMartingit/xk6-mongo) | smoke types   | Load-test Mongo no-SQL databases
![grade C](https://registry.k6.io/module/github.com/JorTurFer/xk6-input-prometheus/grade.svg) [JorTurFer/xk6-input-prometheus](https://github.com/JorTurFer/xk6-input-prometheus) | smoke examples types   | Enables real-time input from prometheus
![grade C](https://registry.k6.io/module/github.com/Juandavi1/xk6-prompt/grade.svg) [Juandavi1/xk6-prompt](https://github.com/Juandavi1/xk6-prompt) | smoke types   | Support for input arguments via UI
![grade A](https://registry.k6.io/module/github.com/LeonAdato/xk6-output-statsd/grade.svg) [LeonAdato/xk6-output-statsd](https://github.com/LeonAdato/xk6-output-statsd) |  🎉  | Enables real-time output of test metrics to a StatsD service
![grade D](https://registry.k6.io/module/github.com/Maksimall89/xk6-output-clickhouse/grade.svg) [Maksimall89/xk6-output-clickhouse](https://github.com/Maksimall89/xk6-output-clickhouse) | build smoke examples types   | Export results to ClickHouse
![grade C](https://registry.k6.io/module/github.com/SYM01/xk6-proxy/grade.svg) [SYM01/xk6-proxy](https://github.com/SYM01/xk6-proxy) | smoke types   | Dynamic proxy support, allow changing the HTTP proxy settings in the script
![grade C](https://registry.k6.io/module/github.com/acuenca-facephi/xk6-read/grade.svg) [acuenca-facephi/xk6-read](https://github.com/acuenca-facephi/xk6-read) | smoke types   | Read files and directories
![grade C](https://registry.k6.io/module/github.com/akiomik/xk6-nostr/grade.svg) [akiomik/xk6-nostr](https://github.com/akiomik/xk6-nostr) | smoke types   | Interact with Nostr relays
![grade C](https://registry.k6.io/module/github.com/anycable/xk6-cable/grade.svg) [anycable/xk6-cable](https://github.com/anycable/xk6-cable) | smoke types   | Test Action Cable and AnyCable functionality
![grade C](https://registry.k6.io/module/github.com/avitalique/xk6-file/grade.svg) [avitalique/xk6-file](https://github.com/avitalique/xk6-file) | smoke types   | Write files
![grade C](https://registry.k6.io/module/github.com/deejiw/xk6-gcp/grade.svg) [deejiw/xk6-gcp](https://github.com/deejiw/xk6-gcp) | smoke types   | A k6 extension for Google Cloud Platform services.
![grade C](https://registry.k6.io/module/github.com/deejiw/xk6-interpret/grade.svg) [deejiw/xk6-interpret](https://github.com/deejiw/xk6-interpret) | smoke examples types   | Interpret Go code
![grade C](https://registry.k6.io/module/github.com/distribworks/xk6-ethereum/grade.svg) [distribworks/xk6-ethereum](https://github.com/distribworks/xk6-ethereum) | smoke types   | K6 extension for ethereum protocols
![grade C](https://registry.k6.io/module/github.com/domsolutions/xk6-fasthttp/grade.svg) [domsolutions/xk6-fasthttp](https://github.com/domsolutions/xk6-fasthttp) | smoke types   | Enable RPS increase & file streaming on HTTP/1.1 requests
![grade A](https://registry.k6.io/module/github.com/elastic/xk6-output-elasticsearch/grade.svg) [elastic/xk6-output-elasticsearch](https://github.com/elastic/xk6-output-elasticsearch) |  🎉  | Export results to Elasticsearch 8.x
![grade C](https://registry.k6.io/module/github.com/frankhefeng/xk6-oauth-pkce/grade.svg) [frankhefeng/xk6-oauth-pkce](https://github.com/frankhefeng/xk6-oauth-pkce) | smoke types   | Generate OAuth PKCE code verifier and code challenge
![grade C](https://registry.k6.io/module/github.com/gjergjsheldija/xk6-mllp/grade.svg) [gjergjsheldija/xk6-mllp](https://github.com/gjergjsheldija/xk6-mllp) | smoke types   | Simple MLLP sender for k6
![grade D](https://registry.k6.io/module/github.com/golioth/xk6-coap/grade.svg) [golioth/xk6-coap](https://github.com/golioth/xk6-coap) | build smoke examples types   | Interact with Constrained Application Protocol endpoints
![grade C](https://registry.k6.io/module/github.com/gpiechnik2/xk6-httpagg/grade.svg) [gpiechnik2/xk6-httpagg](https://github.com/gpiechnik2/xk6-httpagg) | smoke types   | Aggregate HTTP requests into an HTML report
![grade C](https://registry.k6.io/module/github.com/gpiechnik2/xk6-smtp/grade.svg) [gpiechnik2/xk6-smtp](https://github.com/gpiechnik2/xk6-smtp) | smoke types   | Use SMTP protocol to send emails
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-client-prometheus-remote/grade.svg) [grafana/xk6-client-prometheus-remote](https://github.com/grafana/xk6-client-prometheus-remote) | smoke types   | Test Prometheus Remote Write-compatible endpoints
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-client-tracing/grade.svg) [grafana/xk6-client-tracing](https://github.com/grafana/xk6-client-tracing) | smoke types   | Client for load testing distributed tracing backends
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-dashboard/grade.svg) [grafana/xk6-dashboard](https://github.com/grafana/xk6-dashboard) |  🎉  | Create a web-based metrics dashboard
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-disruptor/grade.svg) [grafana/xk6-disruptor](https://github.com/grafana/xk6-disruptor) | smoke examples types   | Inject faults to test 💣
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-exec/grade.svg) [grafana/xk6-exec](https://github.com/grafana/xk6-exec) | smoke types   | Run external commands
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-faker/grade.svg) [grafana/xk6-faker](https://github.com/grafana/xk6-faker) |  🎉  | Generate fake data in your tests
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-kubernetes/grade.svg) [grafana/xk6-kubernetes](https://github.com/grafana/xk6-kubernetes) | smoke types   | Interact with Kubernetes clusters
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-loki/grade.svg) [grafana/xk6-loki](https://github.com/grafana/xk6-loki) | replace smoke types   | Test Grafana Loki log ingestion endpoints
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-output-influxdb/grade.svg) [grafana/xk6-output-influxdb](https://github.com/grafana/xk6-output-influxdb) |  🎉  | Export results to InfluxDB v2
![grade D](https://registry.k6.io/module/github.com/grafana/xk6-output-kafka/grade.svg) [grafana/xk6-output-kafka](https://github.com/grafana/xk6-output-kafka) | build smoke examples types   | Export k6 results in real-time to Kafka
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-output-timescaledb/grade.svg) [grafana/xk6-output-timescaledb](https://github.com/grafana/xk6-output-timescaledb) |  🎉  | Export k6 results to TimescaleDB
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-plugin/grade.svg) [grafana/xk6-plugin](https://github.com/grafana/xk6-plugin) | smoke types   | Create k6 plugins using JavaScript and Node.js
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-python/grade.svg) [grafana/xk6-python](https://github.com/grafana/xk6-python) | smoke types   | Write k6 tests in Python
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-crawler/grade.svg) [grafana/xk6-crawler](https://github.com/grafana/xk6-crawler) |  🎉  | Web crawler API for k6
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-sm/grade.svg) [grafana/xk6-sm](https://github.com/grafana/xk6-sm) |  🎉  | Output extension for Synthetic Monitoring
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-sql/grade.svg) [grafana/xk6-sql](https://github.com/grafana/xk6-sql) |  🎉  | Load-test SQL Servers
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-sql-driver-azuresql/grade.svg) [grafana/xk6-sql-driver-azuresql](https://github.com/grafana/xk6-sql-driver-azuresql) |  🎉  | xk6-sql driver extension for Microsoft Azure SQL database support
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-sql-driver-clickhouse/grade.svg) [grafana/xk6-sql-driver-clickhouse](https://github.com/grafana/xk6-sql-driver-clickhouse) |  🎉  | xk6-sql driver extension for ClickHouse database support
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-sql-driver-mysql/grade.svg) [grafana/xk6-sql-driver-mysql](https://github.com/grafana/xk6-sql-driver-mysql) |  🎉  | xk6-sql driver extension for MySQL database support
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-sql-driver-postgres/grade.svg) [grafana/xk6-sql-driver-postgres](https://github.com/grafana/xk6-sql-driver-postgres) |  🎉  | xk6-sql driver extension for Postgres database support
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-sql-driver-sqlite3/grade.svg) [grafana/xk6-sql-driver-sqlite3](https://github.com/grafana/xk6-sql-driver-sqlite3) |  🎉  | xk6-sql driver extension for SQLite v3 database support
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-sql-driver-sqlserver/grade.svg) [grafana/xk6-sql-driver-sqlserver](https://github.com/grafana/xk6-sql-driver-sqlserver) |  🎉  | xk6-sql driver extension for Microsoft SQL Server database support
![grade A](https://registry.k6.io/module/github.com/grafana/xk6-sql-driver-ramsql/grade.svg) [grafana/xk6-sql-driver-ramsql](https://github.com/grafana/xk6-sql-driver-ramsql) |  🎉  | xk6-sql driver extension for RamSQL database support
![grade B](https://registry.k6.io/module/github.com/grafana/xk6-ssh/grade.svg) [grafana/xk6-ssh](https://github.com/grafana/xk6-ssh) | types   | Use SSH connections in your tests
![grade C](https://registry.k6.io/module/github.com/kelseyaubrecht/xk6-webtransport/grade.svg) [kelseyaubrecht/xk6-webtransport](https://github.com/kelseyaubrecht/xk6-webtransport) | smoke types   | Add support for webtransport protocol
![grade D](https://registry.k6.io/module/github.com/kubeshop/xk6-tracetest/grade.svg) [kubeshop/xk6-tracetest](https://github.com/kubeshop/xk6-tracetest) | build smoke examples types   | Support for Tracetest test execution and tracing client
![grade A](https://registry.k6.io/module/github.com/leonyork/xk6-output-timestream/grade.svg) [leonyork/xk6-output-timestream](https://github.com/leonyork/xk6-output-timestream) |  🎉  | Export results to AWS Timestream
![grade C](https://registry.k6.io/module/github.com/maksimall89/xk6-telegram/grade.svg) [Maksimall89/xk6-telegram](https://github.com/Maksimall89/xk6-telegram) | smoke types   | Interact with Telegram Bots
![grade A](https://registry.k6.io/module/github.com/martymarron/xk6-output-prometheus-pushgateway/grade.svg) [martymarron/xk6-output-prometheus-pushgateway](https://github.com/martymarron/xk6-output-prometheus-pushgateway) |  🎉  | Export results to Prometheus pushgateway
![grade C](https://registry.k6.io/module/github.com/mostafa/xk6-kafka/grade.svg) [mostafa/xk6-kafka](https://github.com/mostafa/xk6-kafka) | smoke examples   | Load test Apache Kafka. Includes support for Avro messages.
![grade C](https://registry.k6.io/module/github.com/nicholasvuono/xk6-playwright/grade.svg) [nicholasvuono/xk6-playwright](https://github.com/nicholasvuono/xk6-playwright) | smoke types   | Browser automation and end-to-end web testing using Playwright
![grade C](https://registry.k6.io/module/github.com/oleiade/xk6-kv/grade.svg) [oleiade/xk6-kv](https://github.com/oleiade/xk6-kv) | smoke types   | Share key-value data between VUs
![grade C](https://registry.k6.io/module/github.com/phymbert/xk6-sse/grade.svg) [phymbert/xk6-sse](https://github.com/phymbert/xk6-sse) | smoke types   | Server Sent Event
![grade C](https://registry.k6.io/module/github.com/pmalhaire/xk6-mqtt/grade.svg) [pmalhaire/xk6-mqtt](https://github.com/pmalhaire/xk6-mqtt) | smoke types   | MQTT extension
![grade C](https://registry.k6.io/module/github.com/skibum55/xk6-git/grade.svg) [skibum55/xk6-git](https://github.com/skibum55/xk6-git) | smoke examples types   | Clone Git repositories from tests
![grade C](https://registry.k6.io/module/github.com/szkiba/xk6-ansible-vault/grade.svg) [szkiba/xk6-ansible-vault](https://github.com/szkiba/xk6-ansible-vault) | smoke examples   | Encrypt and decrypt Ansible Vault
![grade A](https://registry.k6.io/module/github.com/szkiba/xk6-cache/grade.svg) [szkiba/xk6-cache](https://github.com/szkiba/xk6-cache) |  🎉  | Enable vendoring remote HTTP modules to a single source-control-friendly file
![grade C](https://registry.k6.io/module/github.com/szkiba/xk6-csv/grade.svg) [szkiba/xk6-csv](https://github.com/szkiba/xk6-csv) | smoke examples   | Parse CSV values
![grade A](https://registry.k6.io/module/github.com/szkiba/xk6-dotenv/grade.svg) [szkiba/xk6-dotenv](https://github.com/szkiba/xk6-dotenv) |  🎉  | Load env vars from a .env file
![grade C](https://registry.k6.io/module/github.com/szkiba/xk6-g0/grade.svg) [szkiba/xk6-g0](https://github.com/szkiba/xk6-g0) | smoke examples types   | Write k6 tests in golang
![grade A](https://registry.k6.io/module/github.com/szkiba/xk6-output-plugin/grade.svg) [szkiba/xk6-output-plugin](https://github.com/szkiba/xk6-output-plugin) |  🎉  | Dynamic output extension using your favorite programming language
![grade A](https://registry.k6.io/module/github.com/szkiba/xk6-prometheus/grade.svg) [szkiba/xk6-prometheus](https://github.com/szkiba/xk6-prometheus) |  🎉  | Prometheus HTTP exporter for k6
![grade C](https://registry.k6.io/module/github.com/szkiba/xk6-toml/grade.svg) [szkiba/xk6-toml](https://github.com/szkiba/xk6-toml) | smoke examples   | Encode and decode TOML values
![grade A](https://registry.k6.io/module/github.com/szkiba/xk6-top/grade.svg) [szkiba/xk6-top](https://github.com/szkiba/xk6-top) |  🎉  | Updating the current k6 metrics summaries on the terminal during the test run
![grade C](https://registry.k6.io/module/github.com/szkiba/xk6-yaml/grade.svg) [szkiba/xk6-yaml](https://github.com/szkiba/xk6-yaml) | smoke examples   | Encode and decode YAML values
![grade C](https://registry.k6.io/module/github.com/thmshmm/xk6-opentelemetry/grade.svg) [thmshmm/xk6-opentelemetry](https://github.com/thmshmm/xk6-opentelemetry) | smoke types   | Generate OpenTelemetry signals from k6 tests
![grade C](https://registry.k6.io/module/github.com/thotasrinath/xk6-couchbase/grade.svg) [thotasrinath/xk6-couchbase](https://github.com/thotasrinath/xk6-couchbase) | smoke types   | Load-test Couchbase no-SQL databases
![grade C](https://registry.k6.io/module/github.com/tmieulet/xk6-cognito/grade.svg) [tmieulet/xk6-cognito](https://github.com/tmieulet/xk6-cognito) | smoke types   | Get a cognito access token using USER_SRP_AUTH flow
![grade C](https://registry.k6.io/module/github.com/walterwanderley/xk6-stomp/grade.svg) [walterwanderley/xk6-stomp](https://github.com/walterwanderley/xk6-stomp) | smoke types   | Client for STOMP protocol
![grade C](https://registry.k6.io/module/gitlab.com/szkiba/xk6-banner/grade.svg) [szkiba/xk6-banner](https://gitlab.com/szkiba/xk6-banner) | smoke types   | Print ASCII art banner from k6 test
![grade C](https://registry.k6.io/module/github.com/ogarciacar/xk6-sftp/grade.svg) [ogarciacar/xk6-sftp](https://github.com/ogarciacar/xk6-sftp) | smoke types   | SFTP extension for k6
![grade C](https://registry.k6.io/module/github.com/prmuthu/xk6-amqp/grade.svg) [prmuthu/xk6-amqp](https://github.com/prmuthu/xk6-amqp) | smoke types   | To publish and consume messages using AMQP protocol
![grade C](https://registry.k6.io/module/github.com/kressnick25/xk6-ldap/grade.svg) [kressnick25/xk6-ldap](https://github.com/kressnick25/xk6-ldap) | smoke types   | Load-testing for the LDAP protocol
![grade C](https://registry.k6.io/module/github.com/copyleftdev/xk6-edi/grade.svg) [copyleftdev/xk6-edi](https://github.com/copyleftdev/xk6-edi) | smoke types   | k6 extension for generating HIPAA X12 EDI transactions for healthcare load testing


The **issues** column contains the IDs of the failed checkers.