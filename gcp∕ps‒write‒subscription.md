# Usage

To use this module in your Terraform, refer to the below module example:

```hcl
module "gcp_ps_write_subscription" {
  source = "git::ssh://git@github.com/tomaszkubat/terraform.git?ref=gcp/ps-write-subscription/v1.0.1"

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
| [google_pubsub_subscription.data](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/pubsub_subscription) | resource |
| [google_pubsub_subscription.dead_letter](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/pubsub_subscription) | resource |
| [google_pubsub_subscription_iam_binding.data_subscriber](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/pubsub_subscription_iam_binding) | resource |
| [google_pubsub_subscription_iam_binding.dead_letter_subscriber](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/pubsub_subscription_iam_binding) | resource |
| [google_pubsub_topic.dead_letter](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/pubsub_topic) | resource |
| [google_pubsub_topic_iam_binding.dead_letter_publisher](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/pubsub_topic_iam_binding) | resource |
| [google_project.project](https://registry.terraform.io/providers/hashicorp/google/latest/docs/data-sources/project) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_bigquery_data_config"></a> [bigquery\_data\_config](#input\_bigquery\_data\_config) | <REQUIRED> BigQuery config used to write data. | <pre>object({<br/>    project             = string<br/>    dataset             = string<br/>    table               = string<br/>    drop_unknown_fields = bool<br/>    use_table_schema    = bool<br/>    write_metadata      = bool<br/>  })</pre> | n/a | yes |
| <a name="input_bigquery_dead_letter_config"></a> [bigquery\_dead\_letter\_config](#input\_bigquery\_dead\_letter\_config) | <REQUIRED> BigQuery config used to write dead letter. | <pre>object({<br/>    project = string<br/>    dataset = string<br/>    table   = string<br/>  })</pre> | n/a | yes |
| <a name="input_data_topic_id"></a> [data\_topic\_id](#input\_data\_topic\_id) | <REQUIRED> Fully qualified topic id used to get messages from. | `string` | n/a | yes |
| <a name="input_project_id"></a> [project\_id](#input\_project\_id) | <REQUIRED> gcp project id for module resources. | `string` | n/a | yes |
| <a name="input_subscription_name"></a> [subscription\_name](#input\_subscription\_name) | <REQUIRED> Subscription name. | `string` | n/a | yes |

## Outputs

No outputs.

<!-- END_TF_DOCS -->

# Changelog

## `v1.0.1` (2025-05-22)

- :twisted_rightwards_arrows:**[PR #13](https://github.com/tomaszkubat/terraform/pull/13)** - Ps write subscription
- added sa
- added pubsub resources
- added iam
- fixed tf validation

## `v1.0.0` (2025-02-12)

- [PR #9](https://github.com/tomaszkubat/terraform/pull/9) - fix