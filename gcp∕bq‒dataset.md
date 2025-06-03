# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "gcp_bq_dataset" {
  source = "git::ssh://git@github.com/tomaszkubat/terraform.git?ref=gcp/bq-dataset/v1.3.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.0 |
| <a name="requirement_google"></a> [google](#requirement\_google) | >= 6.20 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_google"></a> [google](#provider\_google) | 6.20.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [google_bigquery_dataset.dataset](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/bigquery_dataset) | resource |
| [google_bigquery_table.table](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/bigquery_table) | resource |
| [google_bigquery_table.view](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/bigquery_table) | resource |
| [google_bigquery_table.view_materialized](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/bigquery_table) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_configuration_path"></a> [configuration\_path](#input\_configuration\_path) | <REQUIRED> path to dataset configuration files | `string` | n/a | yes |
| <a name="input_project_id"></a> [project\_id](#input\_project\_id) | <REQUIRED> gc project id | `string` | n/a | yes |
| <a name="input_bq_region"></a> [bq\_region](#input\_bq\_region) | <REQUIRED> BQ region; may be a multiregion | `string` | `"EU"` | no |
| <a name="input_dataset_prefix"></a> [dataset\_prefix](#input\_dataset\_prefix) | <OPTIONAL> dataste prexif | `string` | `""` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_dataset_id"></a> [dataset\_id](#output\_dataset\_id) | n/a |

<!-- END_TF_DOCS -->

# Changelog

## `v1.3.1` (2025-06-03)

- :twisted_rightwards_arrows:**[PR #21](https://github.com/tomaszkubat/terraform/pull/21)** - Pre commit fix
- fixed pre-commit

## `v1.3.0` (2025-05-30)

- :twisted_rightwards_arrows:**[PR #20](https://github.com/tomaszkubat/terraform/pull/20)** - Materialized view
- initialized tf file for external table
- enabled template file for view sql
- feature added materialized view
- terraform format

## `v1.2.1` (2025-05-28)

- :twisted_rightwards_arrows:**[PR #19](https://github.com/tomaszkubat/terraform/pull/19)** - View
- added tf dependency
- fixes
- terraform fmt

## `v1.2.0` (2025-05-27)

- :twisted_rightwards_arrows:**[PR #18](https://github.com/tomaszkubat/terraform/pull/18)** - added new bq-dataset feature - view
- feature view added
- updated docs

## `v1.1.1` (2025-05-07)

- :twisted_rightwards_arrows:**[PR #11](https://github.com/tomaszkubat/terraform/pull/11)** - created global locals
- format

## `v1.1.0` (2025-05-30)

- :twisted_rightwards_arrows:**[PR #20](https://github.com/tomaszkubat/terraform/pull/20)** - Materialized view
- added local path in example
- feature added materialized view
- fixed example
- terraform format

## `v1.1.0` (2025-02-12)

- [PR #10](https://github.com/tomaszkubat/terraform/pull/10) - feature view

## `v1.0.1` (2025-02-12)

- [PR #9](https://github.com/tomaszkubat/terraform/pull/9) - fix

## `v1.0.0` (2025-05-28)

- :twisted_rightwards_arrows:**[PR #19](https://github.com/tomaszkubat/terraform/pull/19)** - View
- fixes

## `v1.0.0` (2025-02-12)

- [PR #8](https://github.com/tomaszkubat/terraform/pull/8) - fix
- added test var