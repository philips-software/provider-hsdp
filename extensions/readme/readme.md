## Overview

This provider allows platform teams to manage resources on the Philips
HealthSuite Digital Platform (HSDP) directly from their Crossplane control
planes, managing HSDP IAM, Tenant, MDM, DBS and Connect resources alongside
infrastructure and application deployments.

> [!Important]
> This provider is not endorsed, supported or approved by HSDP. It is a
> Philips Open Source community managed project. Please do not raise SNOW
> tickets, instead open an issue on the [Github project](https://github.com/philips-software/provider-hsdp/issues).

## Installation

Install the provider by applying the following `Provider` manifest, using the
image tag from the [latest release](https://marketplace.upbound.io/providers/philips-software/provider-hsdp):

```yaml
apiVersion: pkg.crossplane.io/v1
kind: Provider
metadata:
  name: provider-hsdp
spec:
  package: xpkg.upbound.io/philips-software/provider-hsdp:v0.72.0
```

## Configuration

1. **Create a Secret** containing the HSDP IAM service account credentials
   used to authenticate the provider against the HSDP API.
2. **Apply a `ProviderConfig`** to configure the connection:

```yaml
apiVersion: hsdp.crossplane.io/v1beta1
kind: ProviderConfig
metadata:
  name: default
spec:
  credentials:
    source: Secret
    secretRef:
      namespace: crossplane-system
      name: example-creds
      key: credentials
```

### Secret example

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: example-creds
  namespace: crossplane-system
type: Opaque
stringData:
  credentials: |
    {
      "service_id": "iam.service.id.here",
      "service_private_key": "----PRIVATE KEY HERE----",
      "region": "us-east",
      "environment": "client-test",
      "debug_log": "/tmp/crossplane.log"
    }
```

### Supported credential keys

| credential            | description                                                         | Example                 |
|-----------------------|----------------------------------------------------------------------|-------------------------|
| `service_id`          | Service ID of the IAM Service account to use                        |                         |
| `service_private_key` | The RSA private key associated with the IAM Service account         |                         |
| `region`              | The HSDP Region to use                                              | `us-east` or `eu-west`  |
| `environment`         | The HSDP Environment to use                                         | `client-test` or `prod` |
| `debug_log`           | Optional path where debug API traffic is logged in the provider Pod |                         |

## Known limitations

Fields which are marked with `ForceNew` in the Terraform provider do not
trigger recreation of resources via Crossplane currently. This is a
[known issue](https://github.com/upbound/upjet/issues/78) and will be
addressed once [CRD Validation rules support](https://kubernetes.io/blog/2022/09/23/crd-validation-rules-beta/)
becomes widely available.

## License

This project is licensed under the Apache 2.0 License.
