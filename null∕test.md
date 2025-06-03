# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "null_test" {
  source = "git::ssh://git@github.com/tomaszkubat/terraform.git?ref=null/test/v1.0.1"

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

| Name | Version |
|------|---------|
| <a name="provider_random"></a> [random](#provider\_random) | 3.7.2 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [random_string.random](https://registry.terraform.io/providers/hashicorp/random/latest/docs/resources/string) | resource |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_length"></a> [length](#input\_length) | The length of the string | `string` | `16` | no |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_random_string"></a> [random\_string](#output\_random\_string) | Random string value |

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.1` (2025-06-03)

- :twisted_rightwards_arrows:**[PR #21](https://github.com/tomaszkubat/terraform/pull/21)** - Pre commit fix
- fixed pre-commit

## `v1.0.0` (2025-02-12)

- [PR #9](https://github.com/tomaszkubat/terraform/pull/9) - fix