# terraform-cloudflare-lz-wan

Magic WAN GRE and IPsec tunnels and static routes.

A module of the [Cloudflare Landing Zone](https://github.com/CloudflareLandingZone/cflz-management), where the `wan` layer calls it. It knows nothing about accounts, layers or customers: it takes real Cloudflare IDs and validated inputs, and manages one resource group. To manage many, call it with `for_each`.

## Usage

```hcl
module "wan" {
  source  = "CloudflareLandingZone/lz-wan/cloudflare"
  version = "~> 1.0"

  account_id = "0123456789abcdef0123456789abcdef"

  # One tunnel of each type. psk is left unset so Cloudflare generates it, which
  # keeps a credential out of the example and out of state.
  ipsec_tunnels = [
    {
      name                = "site-ipsec-01"
      description         = "Example site, primary circuit"
      cloudflare_endpoint = "192.0.2.10"
      customer_endpoint   = "203.0.113.10"
      interface_address   = "10.252.0.0/31"

      # Every health_check field is set, so each of its validations is exercised.
      health_check = {
        enabled   = true
        direction = "bidirectional"
        rate      = "mid"
        type      = "reply"
      }
    },
  ]

  gre_tunnels = [
    {
      name                = "site-gre-01"
      description         = "Example site, secondary circuit"
      cloudflare_endpoint = "192.0.2.10"
      customer_endpoint   = "203.0.113.11"
      interface_address   = "10.252.0.2/31"

      health_check = {
        enabled   = true
        direction = "unidirectional"
        rate      = "mid"
        type      = "request"
        target    = "10.10.0.1"
      }
    },
  ]

  # One prefix down both tunnels, active/standby. tunnel_name rather than nexthop
  # exercises the module's derivation of the customer side of each /31.
  static_routes = [
    {
      prefix      = "10.10.0.0/16"
      tunnel_name = "site-ipsec-01"
      priority    = 100
      description = "Example site LAN, preferred path"
    },
    {
      prefix      = "10.10.0.0/16"
      tunnel_name = "site-gre-01"
      priority    = 200
      description = "Example site LAN, standby path"
    },
  ]
}
```

The values are placeholders, taken from [examples/basic](examples/basic/main.tf). Every input is documented in its description in [variables.tf](variables.tf), which the Registry shows under Inputs. The module declares no provider block: configure `provider "cloudflare" {}` in the calling root module.

## Requirements

| Name | Version |
|---|---|
| terraform | `>= 1.12.0` |
| cloudflare/cloudflare | `~> 5.7` |

## Examples

- [basic](examples/basic) - planned offline by this repository's CI on every push

## Versioning

Releases are SemVer tags. A major version makes existing input invalid, removes an output, or changes resource addresses so that something is replaced. Minor versions add inputs, still backwards compatible; patch versions fix. The next version is set by `#major`, `#minor` or `#patch` in the commits since the last tag.

## Contributing

The module is developed here: open issues and pull requests in this repository. Commit messages and pull request titles follow Conventional Commits and carry `#major`, `#minor` or `#patch`, which sets the next version. The conventions every module follows are in [terraform-cloudflare-lz-template](https://github.com/CloudflareLandingZone/terraform-cloudflare-lz-template). The layers in [cflz-management](https://github.com/CloudflareLandingZone/cflz-management) take a new version when their pinned `version` is bumped.

## Licence

Apache License 2.0 - see [LICENSE](LICENSE) and [NOTICE](NOTICE).

Cloudflare is a trademark of Cloudflare, Inc. This is an independent community project, not affiliated with, endorsed by or sponsored by Cloudflare, Inc.
