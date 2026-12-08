# AWS Loadbalancer

Create an application or network load balancer, pre-setup for Vy's use-cases.

With ALBs you get a secure setup for HTTP(S) based workloads, without much hassle 🎉

- [Upgrading to 5.2.0: new default `ssl_policy`](#upgrading-to-520-new-default-ssl_policy)
- [Usage](#usage)
- [Examples](#examples)
- [Relevant Repositories](#relevant-repositories)

## Upgrading to 5.2.0: new default `ssl_policy`

> [!WARNING]
> [**5.2.0**](https://github.com/nsbno/terraform-aws-loadbalancer/releases/tag/5.2.0) changes the default `ssl_policy` from `ELBSecurityPolicy-TLS-1-2-2017-01` to [`ELBSecurityPolicy-TLS13-1-2-Res-PQ-2025-09`](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/describe-ssl-policies.html), which adds TLS 1.3 and post-quantum key exchange. If you don't set `ssl_policy`, your HTTPS listeners change on the next apply.
>
> The new policy drops the TLS 1.2 CBC and RSA key exchange ciphers. Old clients may fail to connect: Java 7, Windows 7 / Server 2008 R2, Safari 8 / iOS 8, and legacy or IoT devices. Check the `tls_cipher` field in the [connection logs](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/load-balancer-connection-logs.html) if you're unsure.
>
> To keep the old ciphers and still get TLS 1.3 and post-quantum key exchange:
>
> ```hcl
> ssl_policy = "ELBSecurityPolicy-TLS13-1-2-Ext1-PQ-2025-09"
> ```

## Usage

Remember to check out the [**variables**](variables.tf) and [**outputs**](outputs.tf) to see all options.

Set this module up in your `<account>-aws` repository!

```hcl
module "loadbalancer" {
  source = "github.com/nsbno/terraform-aws-loadbalancer?ref=x.y.z"

  type = "application"

  name_prefix = "infrademo"
  vpc_id      = data.aws_vpc.main.id
  subnet_ids  = data.aws_subnet_ids.public.ids

  certificate_arns = [
    aws_acm_certificate.vydev_io.arn,
    aws_acm_certificate.vy_no.arn,
    aws_acm_certificate.vy_se.arn
  ]
}
```

## Examples

- [Basic Example](examples/basic/main.tf): Basic example
- [Example with Access Logging](examples/with_access_logs/main.tf): Example with access logging

## Relevant Repositories

- [`nsbno/terraform-aws-ecs-service`](https://github.com/nsbno/terraform-aws-ecs-service): Easily set up a container based service with links back to this loadbalancer.
