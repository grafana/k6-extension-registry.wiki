Metrics made from the content of the k6 extension registry are listed here, broken down according to different aspects. The page is automatically updated when the registry changes.

## Extensions by Grade

Metrics by extension compliance grades. The grade for the fully compliant (without issue) extension is A.

```mermaid
pie showData 
"A" : 23
"B" : 1
"C" : 46
"D" : 4
```

<div align="center">

Metric | Description | Value
-------|-------|------------


</div>

## Extensions by Issue

Metrics by extension compliance issues. Since an extension may have several compliance issues, the sum of the values may be greater than the total number of extensions.

```mermaid
pie showData title 
"build" : 4
"examples" : 14
"replace" : 1
"smoke" : 50
"types" : 46
```

<div align="center">

Metric | Description | Value
-------|-------|------------
issue_build_count | Number of extensions not buildable with the latest k6 version | 4
issue_examples_count | Number of extensions without examples directory | 14
issue_replace_count | Number of extensions with replace directive in go.mod | 1
issue_smoke_count | Number of extensions without smoke test script | 50
issue_types_count | Number of extensions without API declaration file | 46


</div>

## Extensions by Tier

```mermaid
pie showData
"community" : 61
"official" : 14
```

<div align="center">

Metric | Description | Value
-------|-------|------------
tier_community_count | Number of extension in the community' tier | 61
tier_official_count | Number of extensions in the 'official' tier | 14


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
extension_count | The total number of extensions | 75 
grade_a_count | Number of A-grade extensions | 23 
grade_b_count | Number of B-grade extensions | 1 
grade_c_count | Number of C-grade extensions | 46 
grade_d_count | Number of D-grade extensions | 4 
issue_build_count | Number of extensions not buildable with the latest k6 version | 4 
issue_examples_count | Number of extensions without examples directory | 14 
issue_replace_count | Number of extensions with replace directive in go.mod | 1 
issue_smoke_count | Number of extensions without smoke test script | 50 
issue_types_count | Number of extensions without API declaration file | 46 
tier_community_count | Number of extension in the community' tier | 61 
tier_official_count | Number of extensions in the 'official' tier | 14 


</div>

Metrics can be downloaded in [JSON format](https://registry.k6.io/metrics.json) using the command below.

```bash
curl 'https://registry.k6.io/metrics.json'
```
