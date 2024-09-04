---
marp: true
theme: uncover
---

## k6 Extension Registry Reloaded

https://registry.k6.io
+
https://github.com/grafana/k6-extension-registry

<!--
This is a short presentation and demo about k6 extension registry refactoring.

The primary motivator was that k6 binary provisioning would rely heavily on the extension catalog. The extension catalog is an alternative representation of the extension registry.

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

<!--

Let's see what a registry entry looks like before the refactor.

There is an extensions.json file somewhere 2-3 levels deep in the k6-docs repository. That is, the registry is a second-class citizen in a documentation repository.

As we can see, the format of JSON is special, arrays with a small number of elements in a row. Most editors do not format JSON in this way, I also had difficulty with this when I registered my first extensions.
This formatting is probably for better readability.

A more serious problem is that there is no JSON schema for validating and documenting the content of the file.

The tier property accidentally became an array type, even though an extension belongs to either the community or official tier.

There is a cloudEnabled flag, but this is not scalable to multiple products. For example, if an extension is only available in synthetic monitoring.

There are irrelevant, unused properties such as author or logo. These are just unnecessary noise during registration (is it necessary?, what should the logo be? and so on)

The value of certain properties is not updated, it is outdated. For example, the number of stars.
-->

---

### before: problems

- second-class citizen in the **k6-docs** repo
- specially formatted JSON
- no JSON schema for validation and documentation
- the **tier** property is an array by mistake
- product list cannot be extended (**cloudEnabled**)
- irrelevant and unused properties (**author**, **logo**)
- properties with outdated values (**stars**)

<!--

The problems with the current registry are summarized here.

-->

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

<!--

k6 binary provisioning has new requirements for the registry.

Some new properties are needed.

Extension catalogs should be automatically generated from the registry.

The ET team should take over ownership of the registry.

Overall, the problems and new requirements made the refactor necessary.

-->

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

<!--

This is how an entry looks like after the registry refactor.

The registry is a first-class citizen with its own repository.

YAML format is human friendly, compact and readable.

The tier property has been corrected.

The availability of the extension can be specified per product. The solution can be scaled to more products in the future.

Only mandatory properties are registered. The other properties are collected automatically using the repository manager API.

Extension catalogs are automatically generated from the registry and its subsets.

-->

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

<!-- 

Here you can see how a generated registry entry looks like. The generation is done automatically from the source of the registry.

-->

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

<!--

And some bonuses

The k6registry tool, which generates the registry and catalog, can be used for custom registry/catalog maintenance.

Compliance checks are also run automatically and their results are stored in the registry.

And one of the greatest things: a compliance badge is created for each extension.

Compliance checks are also available in the form of the k6lint command-line tool.

Both GitHub and GitLab APIs are supported for collecting repository metadata.

Finally, an unusual solution: the registry, subsets of the registry, the catalogs generated from them, and the compliance badges are available in an OpenAPI-based service. The specialty of this service is that it is provided by GitHub Pages.


-->