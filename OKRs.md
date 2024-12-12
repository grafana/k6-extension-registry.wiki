Objective and Key Results for **official k6 extensions** based on the contents of the k6 extension registry.


## Objective

Official extensions must meet all compliance requirements.

## Key Results

### Grade: 43%

All official extensions should have a compliance grade of A.


Grade | Count
------|------
A | 6
B | 2
C | 6


### No Issues: 43%

Official extensions should not have compliance issues.


Has Issues | No Issues
-----------|----------
8 | 6



## To-do's

The following extensions have compliance issues. The goal is to fix these issues and empty the table.

Name | Issues | Description
-----|--------|------------
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-client-prometheus-remote/grade.svg) [xk6-client-prometheus-remote](https://github.com/grafana/xk6-client-prometheus-remote) | smoke types   | Test Prometheus Remote Write performance
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-disruptor/grade.svg) [xk6-disruptor](https://github.com/grafana/xk6-disruptor) | smoke examples types   | Inject faults to test 💣
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-exec/grade.svg) [xk6-exec](https://github.com/grafana/xk6-exec) | smoke types   | Run external commands
![grade B](https://registry.k6.io/module/github.com/grafana/xk6-faker/grade.svg) [xk6-faker](https://github.com/grafana/xk6-faker) | smoke   | Generate random fake data
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-kubernetes/grade.svg) [xk6-kubernetes](https://github.com/grafana/xk6-kubernetes) | smoke types   | Interact with Kubernetes clusters
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-sm/grade.svg) [xk6-sm](https://github.com/grafana/xk6-sm) | smoke examples types   | Output extension for Synthetic Monitoring
![grade B](https://registry.k6.io/module/github.com/grafana/xk6-sql/grade.svg) [xk6-sql](https://github.com/grafana/xk6-sql) | smoke   | Load-test SQL Servers
![grade C](https://registry.k6.io/module/github.com/grafana/xk6-ssh/grade.svg) [xk6-ssh](https://github.com/grafana/xk6-ssh) | smoke types   | SSH


**Explanation of compliance checks:**
  - `smoke` - checks if the smoke test script exists and runs successfully (`smoke.js`, `smoke.ts`, `smoke.test.js` or `smoke.test.ts` in the `test`,`tests`, `examples` or the base directory)
  - `types` - checks if the TypeScript API declaration file exists (`index.d.ts` in the `docs`, `api-docs` or the base directory)
  - `examples` - checks if there are files in the `examples` directory

