---
marp: true
theme: uncover
---

## k6 Extension Registry ...

# ...Reloaded

https://registry.k6.io
+
https://github.com/grafana/k6-extension-registry

<!--
-->

---

### before: source

> As I recall, it's in the **k6-docs** repo **somewhere**...

```json
{
  "name": "xk6-sql",
  "description": "Load-test SQL Servers (PostgreSQL, MySQL and SQLite3 for now)",
  "url": "https://github.com/grafana/xk6-sql",
  "logo": "",
  "author": {
    "name": "Ivan Mirić",
    "url": "https://github.com/imiric"
  },
  "stars": "46",
  "type": ["JavaScript"],
  "categories": ["Data"],
  "tiers": ["Official"],
  "cloudEnabled": false
}
```

---

### before: problems

- second-class citizen in the **k6-docs** repo
- specially formatted JSON
- no JSON schema for validation and documentation
- the **tier** property is an array by mistake
- product list cannot be extended (**cloudEnabled**)
- irrelevant and unused properties (**author**, **logo**)
- properties with outdated values (**stars**)

---

### new requirements

- binary provisioning resolver
  - add property for JavaScript import paths
  - add property for output names
  - add property for available versions
  - add property for go module path
  - generate extension catalog
- transfer ownership to the ET team


&nbsp;
&nbsp;

> Extend or refactor, that is the question

---

### after: source

> It is in the **root** of the **k6-extension-registry** repo

&nbsp;

```yaml
- module: github.com/grafana/xk6-sql
  description: Load-test SQL Servers (PostgreSQL, MySQL and SQLite3 for now)
  tier: official
  products:
    - oss
    - cloud
  imports:
    - k6/x/sql
  categories:
    - data
```

---

### after: solved

- first-class citizen in the **k6-extension-registry** repo
- compact readable YAML without special formatting
- JSON schema for validation and documentation
- type of the **tier** property is corrected
- extensible product list (**products** array)
- only register mandatory properties
- dynamic properties are kept up to date
- automatic extension catalog generation

---

### after: generated

```json
{
  "categories": [ "data" ],
  "compliance": { "grade": "A", "level": 100 },
  "description": "Load-test SQL Servers (PostgreSQL, MySQL and SQLite3 for now)",
  "imports": [ "k6/x/sql" ],
  "module": "github.com/grafana/xk6-sql",
  "products": [ "oss", "cloud" ],
  "repo": {
    "clone_url": "https://github.com/grafana/xk6-sql.git",
    "description": "k6 extension to load test RDBMSs (PostgreSQL, MySQL, MS SQL and SQLite3)",
    "homepage": "https://github.com/grafana/xk6-sql",
    "license": "Apache-2.0",
    "name": "xk6-sql",
    "owner": "grafana",
    "public": true,
    "stars": 106,
    "timestamp": 1721400602,
    "topics": [ "k6", "sql", "xk6" ],
    "url": "https://github.com/grafana/xk6-sql"
  },
  "tier": "official",
  "versions": [
    "v0.4.0",
    "v0.3.0",
    "v0.2.1",
    "v0.2.0",
    "v0.1.1",
    "v0.1.0",
    "v0.0.1"
  ]
}
```

---

### after: bonus

- tooling for custom registry [grafana/k6registry](https://github.com/grafana/k6registry)
- compliance checks (also known as lint)
  - compliance level (0-100%)
  - compliance grade (A-F)
- compliance badge for each extension (![xk6-sql](https://registry.k6.io/module/github.com/grafana/xk6-sql/badge.svg))
- command line linter tool [grafana/k6lint](https://github.com/grafana/k6lint)
- metadata from GitHub and GitLab repos
- OpenAPI based service https://registry.k6.io
