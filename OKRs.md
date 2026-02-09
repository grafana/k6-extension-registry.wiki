Objective and Key Results for **official k6 extensions** based on the contents of the k6 extension registry.


## Objective

Official extensions must pass all compliance checks.

## Key Results

### Pass all checks: 0 / 10 (0%)



The following extensions have compliance issues.

Name | Description | Issues
-----|-------------|--------
[grafana/xk6-dns](https://github.com/grafana/xk6-dns) | DNS resolution and lookups in your tests | vulnerability 
[grafana/xk6-faker](https://github.com/grafana/xk6-faker) | Generate fake data in your tests | security vulnerability 
[grafana/xk6-icmp](https://github.com/grafana/xk6-icmp) | ICMP protocol support for k6 | vulnerability 
[grafana/xk6-mqtt](https://github.com/grafana/xk6-mqtt) | MQTT protocol support for k6 | vulnerability 
[grafana/xk6-redis](https://github.com/grafana/xk6-redis) | Extension for Redis database | vulnerability 
[grafana/xk6-sql](https://github.com/grafana/xk6-sql) | Load-test SQL Servers | vulnerability 
[grafana/xk6-sql-driver-mysql](https://github.com/grafana/xk6-sql-driver-mysql) | xk6-sql driver extension for MySQL database support | vulnerability build 
[grafana/xk6-sql-driver-postgres](https://github.com/grafana/xk6-sql-driver-postgres) | xk6-sql driver extension for Postgres database support | vulnerability build 
[grafana/xk6-ssh](https://github.com/grafana/xk6-ssh) | Use SSH connections in your tests | vulnerability 

**Explanation of compliance checks:**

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

