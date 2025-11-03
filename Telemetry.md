Metrics made from the content of the k6 extension registry are listed here, broken down according to different aspects. The page is automatically updated when the registry changes.


## Extensions by Issue

Metrics by extension compliance issues. Since an extension may have several compliance issues, the sum of the values may be greater than the total number of extensions.

```mermaid
pie showData title 
"build" : 14
"module" : 14
"versions" : 14
```

<div align="center">

Metric | Description | Value
-------|-------|------------
issue_build_count | Number of extensions not buildable with the latest k6 version | 14
issue_module_count | Number of extensions without valid go.mod | 14
issue_versions_count | Number of extensions without semantic versioning git tags | 14


</div>

## Extensions by Tier

```mermaid
pie showData
"community" : 10
"official" : 9
```

<div align="center">

Metric | Description | Value
-------|-------|------------
tier_community_count | Number of extension in the community' tier | 10
tier_official_count | Number of extensions in the 'official' tier | 9


</div>

## Extensions by Type

Metrics by extension type. Since an extension can implement both JavaScript and Output extensions, the sum of the values can be greater than the total number of extensions.

```mermaid
pie showData
```

<div align="center">

Metric | Description | Value
-------|-------|------------


</div>

## All metrics

The table below contains all available metrics from the registry.

<div align="center">

Metric | Description | Value
-------|-------|------------
extension_count | The total number of extensions | 19 
issue_build_count | Number of extensions not buildable with the latest k6 version | 14 
issue_module_count | Number of extensions without valid go.mod | 14 
issue_versions_count | Number of extensions without semantic versioning git tags | 14 
tier_community_count | Number of extension in the community' tier | 10 
tier_official_count | Number of extensions in the 'official' tier | 9 


</div>

Metrics can be downloaded in [JSON format](https://registry.k6.io/metrics.json) using the command below.

```bash
curl 'https://registry.k6.io/metrics.json'
```
