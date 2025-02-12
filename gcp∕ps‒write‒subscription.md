# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "gcp_ps_write_subscription" {
  source = "git::ssh://git@github.com/tomaszkubat/terraform.git?ref=gcp/ps-write-subscription/v1.0.0"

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

No providers.

## Modules

No modules.

## Resources

No resources.

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_project_id"></a> [project\_id](#input\_project\_id) | <REQUIRED> gc project id | `string` | n/a | yes |
| <a name="input_test_var"></a> [test\_var](#input\_test\_var) | <TEST> | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.0` (2025-02-12)

- [PR #9](https://github.com/tomaszkubat/terraform/pull/9) - fix