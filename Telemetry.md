Metrics made from the content of the k6 extension registry are listed here, broken down according to different aspects. The page is automatically updated when the registry changes.

## Extensions by Grade

Metrics by extension compliance grades. The grade for the fully compliant (without issue) extension is A.

```mermaid
pie showData 
"A" : 22
"B" : 2
"C" : 44
"D" : 4
"E" : 1
```

<div align="center">

Metric | Description | Value
-------|-------|------------
registry_grade_a_count | Number of A-grade extensions | 22
registry_grade_b_count | Number of B-grade extensions | 2
registry_grade_c_count | Number of C-grade extensions | 44
registry_grade_d_count | Number of D-grade extensions | 4
registry_grade_e_count | Number of E-grade extensions | 1


</div>

## Extensions by Issue

Metrics by extension compliance issues. Since an extension may have several compliance issues, the sum of the values may be greater than the total number of extensions.

```mermaid
pie showData title 
"build" : 5
"codeowners" : 1
"examples" : 16
"replace" : 2
"smoke" : 51
"types" : 44
```

<div align="center">

Metric | Description | Value
-------|-------|------------
registry_issue_build_count | Number of extensions not buildable with the latest k6 version | 5
registry_issue_codeowners_count | Number of extensions without CODEOWNERS file | 1
registry_issue_examples_count | Number of extensions without examples directory | 16
registry_issue_replace_count | Number of extensions with replace directive in go.mod | 2
registry_issue_smoke_count | Number of extensions without smoke test script | 51
registry_issue_types_count | Number of extensions without API declaration file | 44


</div>

## Extensions by Tier

Metrics by support. Unofficial extensions are actually community-supported extensions, they were only displayed for better visibility. Since the unofficial extensions also appear in the community extensions metric, the sum of the values is greater than the total number of extensions.

```mermaid
pie showData
"community" : 59
"official" : 14
"unofficial" : 11
```

<div align="center">

Metric | Description | Value
-------|-------|------------
registry_tier_community_count | Number of extension in the community' tier | 59
registry_tier_official_count | Number of extensions in the 'official' tier | 14
registry_tier_unofficial_count | Number of unofficial extensions | 11


</div>

## Extensions by Product

Metrics by product. Since an extension may be supported in several products, the sum of the values may be greater than the total number of extensions.

```mermaid
pie showData
"Grafana Cloud k6" : 4
"Grafana k6" : 72
"Synthetic Monitoring" : 2
```

<div align="center">

Metric | Description | Value
-------|-------|------------
registry_product_cloud_count | Number of extensions available in Grafana Cloud k6 | 4
registry_product_oss_count | Number of extensions available in Grafana k6 | 72
registry_product_synthetic_count | Number of extensions available in Synthetic Monitoring | 2


</div>

## Extensions by Category

Metrics by extension category. Since an extension can belong to several categories, the sum of the value can be greater than the total number of extensions.

```mermaid
pie showData
"authentication" : 2
"browser" : 1
"data" : 24
"kubernetes" : 2
"messaging" : 11
"misc" : 16
"observability" : 12
"protocol" : 10
"reporting" : 13
```

<div align="center">

Metric | Description | Value
-------|-------|------------
registry_category_authentication_count | Number of extensions in the 'authentication' category | 2
registry_category_browser_count | Number of extensions in the 'browser' category | 1
registry_category_data_count | Number of extensions in the 'data' category | 24
registry_category_kubernetes_count | Number of extensions in the 'kubernetes' category | 2
registry_category_messaging_count | Number of extensions in the 'messaging' category | 11
registry_category_misc_count | Number of extensions in the 'misc' category | 16
registry_category_observability_count | Number of extensions in the 'observability' category | 12
registry_category_protocol_count | Number of extensions in the 'protocol' category | 10
registry_category_reporting_count | Number of extensions in the 'reporting' category | 13


</div>

## Extensions by Type

Metrics by extension type. Since an extension can implement both JavaScript and Output extensions, the sum of the values can be greater than the total number of extensions.

```mermaid
pie showData
"javascript" : 58
"output" : 16
```

<div align="center">

Metric | Description | Value
-------|-------|------------
registry_type_javascript_count | Number of JavaScript extension | 58
registry_type_output_count | Number of Output extension | 16


</div>

## All metrics

The table below contains all available metrics from the registry.

<div align="center">

Metric | Description | Value
-------|-------|------------
registry_category_authentication_count | Number of extensions in the 'authentication' category | 2 
registry_category_browser_count | Number of extensions in the 'browser' category | 1 
registry_category_data_count | Number of extensions in the 'data' category | 24 
registry_category_kubernetes_count | Number of extensions in the 'kubernetes' category | 2 
registry_category_messaging_count | Number of extensions in the 'messaging' category | 11 
registry_category_misc_count | Number of extensions in the 'misc' category | 16 
registry_category_observability_count | Number of extensions in the 'observability' category | 12 
registry_category_protocol_count | Number of extensions in the 'protocol' category | 10 
registry_category_reporting_count | Number of extensions in the 'reporting' category | 13 
registry_cgo_count | Number of extensions requiring cgo | 1 
registry_extension_count | The total number of extensions | 73 
registry_grade_a_count | Number of A-grade extensions | 22 
registry_grade_b_count | Number of B-grade extensions | 2 
registry_grade_c_count | Number of C-grade extensions | 44 
registry_grade_d_count | Number of D-grade extensions | 4 
registry_grade_e_count | Number of E-grade extensions | 1 
registry_issue_build_count | Number of extensions not buildable with the latest k6 version | 5 
registry_issue_codeowners_count | Number of extensions without CODEOWNERS file | 1 
registry_issue_examples_count | Number of extensions without examples directory | 16 
registry_issue_replace_count | Number of extensions with replace directive in go.mod | 2 
registry_issue_smoke_count | Number of extensions without smoke test script | 51 
registry_issue_types_count | Number of extensions without API declaration file | 44 
registry_product_cloud_count | Number of extensions available in Grafana Cloud k6 | 4 
registry_product_oss_count | Number of extensions available in Grafana k6 | 72 
registry_product_synthetic_count | Number of extensions available in Synthetic Monitoring | 2 
registry_tier_community_count | Number of extension in the community' tier | 59 
registry_tier_official_count | Number of extensions in the 'official' tier | 14 
registry_tier_unofficial_count | Number of unofficial extensions | 11 
registry_type_javascript_count | Number of JavaScript extension | 58 
registry_type_output_count | Number of Output extension | 16 


</div>

Metrics can be downloaded in [JSON format](https://registry.k6.io/metrics.json) using the command below.

```bash
curl 'https://registry.k6.io/metrics.json'
```
