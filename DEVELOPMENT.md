# Developing

Run code-generation pipeline:
```console
go run cmd/generator/main.go "$PWD"
```

Run against a Kubernetes cluster:

```console
make run
```

Build, push, and install:

```console
make all
```

Build binary:

```console
make build
```

## Update provider version

Bumping the bundled `terraform-provider-hsdp` to `vX.Y.Z` touches several files.
The steps below are what a full bump looks like end to end.

1. **`Makefile`** — set `TERRAFORM_PROVIDER_VERSION := X.Y.Z` (no `v` prefix here).

2. **`config/provider.go`** — update the build label passed to `hsdp.Provider(...)`.
   The convention is the minor-version floor of the release, e.g. release `1.3.2`
   uses `hsdp.Provider("v1.3.0")`. This string is only a cosmetic build tag.

3. **Update the Go module** (this also pulls transitive upgrades):

   ```shell
   go get github.com/philips-software/terraform-provider-hsdp@vX.Y.Z
   go mod tidy
   ```

4. **Regenerate everything.** Remove `.work` first so stale terraform lock files
   and pulled docs don't pin the old version:

   ```shell
   rm -fr .work
   make generate build
   ```

   `make generate` regenerates `config/schema.json` (from the terraform provider
   schema), `config/provider-metadata.yaml` (scraped from the provider's pulled
   `docs/resources`), and all code under `apis/` and `internal/controller`.

5. **Verify:**

   ```shell
   go build ./...
   go vet ./...
   go test ./...
   ```

### Gotcha: transitive dependency build breaks

A provider bump can drag in newer `hashicorp/terraform-plugin-*` modules whose
interfaces don't line up. For example, updating to provider `1.3.2` pulled in
`terraform-plugin-go v0.31.0`, which adds a `GenerateResourceConfig` method to
the provider-server interface. The pinned `terraform-plugin-framework v1.15.0`
did not implement it, so `go build ./...` failed with:

```
*Server does not implement tfprotov6.ProviderServer (missing method GenerateResourceConfig)
```

The fix is to bump `terraform-plugin-framework` to the first version that
implements the new method (v1.19.0 in that case):

```shell
go get github.com/hashicorp/terraform-plugin-framework@vX.Y.Z
go mod tidy
```

To find the right version, list available releases with
`go list -m -versions github.com/hashicorp/terraform-plugin-framework` and check
which one adds the missing method under `internal/proto6server/`.

## Publish to marketplace

First login to Upbound:

```shell
up login
```

### authenticate

If your session has expired you need to authenticate against the private `xpkg.upbound.io` repository first

Session token can be found like this [(see details)](https://github.com/crossplane/crossplane/issues/4785#issuecomment-1759953441):

```shell
cat ~/.up/config.json|jq -r .upbound.profiles.default.session
```

Then login:

```shell
$ docker login xpkg.upbound.io
username: _token
password: # paste the session token
```

Finally, publish:

```shell
make build.all publish.artifacts XPKG_REG_ORGS=xpkg.upbound.io/philips-software
```
