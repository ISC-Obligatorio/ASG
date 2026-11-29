# ASG
<!-- BEGIN_TF_DOCS -->
## Requirements

No requirements.

## Providers

| Name | Version |
| ---- | ------- |
| <a name="provider_aws"></a> [aws](#provider\_aws) | n/a |

## Modules

No modules.

## Resources

| Name | Type |
| ---- | ---- |
| [aws_autoscaling_group.ASG](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/resources/autoscaling_group) | resource |

## Inputs

| Name | Description | Type | Default | Required |
| ---- | ----------- | ---- | ------- | :------: |
| <a name="input_asg_subnet_publica_1"></a> [asg\_subnet\_publica\_1](#input\_asg\_subnet\_publica\_1) | n/a | `any` | n/a | yes |
| <a name="input_asg_subnet_publica_2"></a> [asg\_subnet\_publica\_2](#input\_asg\_subnet\_publica\_2) | n/a | `any` | n/a | yes |
| <a name="input_launch_template_id"></a> [launch\_template\_id](#input\_launch\_template\_id) | n/a | `any` | n/a | yes |
| <a name="input_target_group_arn"></a> [target\_group\_arn](#input\_target\_group\_arn) | n/a | `any` | n/a | yes |

## Outputs

| Name | Description |
| ---- | ----------- |
| <a name="output_asg_id"></a> [asg\_id](#output\_asg\_id) | n/a |
| <a name="output_asg_name"></a> [asg\_name](#output\_asg\_name) | n/a |
| <a name="output_health_status"></a> [health\_status](#output\_health\_status) | Para mostrar cuando las instancias estén Healthy (la paso a main) |
| <a name="output_instances_status"></a> [instances\_status](#output\_instances\_status) | n/a |
| <a name="output_lb-dns"></a> [lb-dns](#output\_lb-dns) | DNS |
<!-- END_TF_DOCS -->