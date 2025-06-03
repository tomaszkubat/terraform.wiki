# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "gcp_bq_dataset_example_tf" {
  source = "git::ssh://git@github.com/tomaszkubat/terraform.git?ref=gcp/bq-dataset/example/tf/v1.1.1"

  # See inputs below for additional required parameters
}
```

# Attributes

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.0 |

## Providers

No providers.

## Modules

| Name | Source | Version |
|------|--------|---------|
| <a name="module_bq_dataset_example_usage"></a> [bq\_dataset\_example\_usage](#module\_bq\_dataset\_example\_usage) | ./../../ | n/a |

## Resources

No resources.

## Inputs

No inputs.

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.1.1` (2025-06-03)

- :twisted_rightwards_arrows:**[PR #21](https://github.com/tomaszkubat/terraform/pull/21)** - Pre commit fix
- fixed pre-commit

## `v1.1.0` (2025-05-30)

- :twisted_rightwards_arrows:**[PR #20](https://github.com/tomaszkubat/terraform/pull/20)** - Materialized view
- added local path in example
- feature added materialized view
- fixed example
- terraform format

## `v1.0.0` (2025-05-28)

- :twisted_rightwards_arrows:**[PR #19](https://github.com/tomaszkubat/terraform/pull/19)** - View
- fixes