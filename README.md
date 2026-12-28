<h1 align="center">Infralib Releases</h1>

<p align="center">
  <strong>Retired. Entigo Infralib releases are published as OCI packages.</strong>
</p>

<p align="center">
  <a href="LICENSE.txt"><img src="https://img.shields.io/github/license/entigolabs/entigo-infralib-release" alt="License"></a>
  <a href="https://www.entigo.com/infralib"><img src="https://img.shields.io/badge/website-entigo.com%2Finfralib-blue" alt="Website"></a>
</p>

<p align="center">
  <a href="https://github.com/entigolabs/entigo-infralib-agent">Agent</a> ·
  <a href="https://github.com/entigolabs/entigo-infralib">Modules (development)</a> ·
  <a href="https://www.entigo.com/infralib">Website</a>
</p>

---

> **This repository is retired and archived.** It received its last release with `v1.26.18`; nothing newer will be published here. The existing tags stay readable, so configurations that reference them keep working, but they get no updates. Releases of [entigo-infralib](https://github.com/entigolabs/entigo-infralib) are published as OCI packages; switch to them as shown below.

## Moving to the OCI packages

Every release is published to two registries with the same content and digests. Both can be read without logging in:

- `public.ecr.aws/entigolabs/entigo-infralib-release`
- `ghcr.io/entigolabs/entigo-infralib-release`

The versions are the [releases of entigo-infralib](https://github.com/entigolabs/entigo-infralib/releases). An OCI tag is the version without the leading `v` (`1.26.20` for release `v1.26.20`).

**Agent configuration**

Replace the git URL in `sources` with one of the registries. The agent follows the latest release as before.

```yaml
sources:
  # was: https://github.com/entigolabs/entigo-infralib-release
  - url: oci://public.ecr.aws/entigolabs/entigo-infralib-release
```

**OpenTofu** (1.10 or newer)

A module is at `<registry>/<type>/<module>`:

```hcl
module "main" {
  # was: git::https://github.com/entigolabs/entigo-infralib-release.git//modules/aws/vpc?ref=v1.26.18
  source                 = "oci://public.ecr.aws/entigolabs/entigo-infralib-release/aws/vpc?tag=1.26.20"
  prefix                 = "dev-net-main"
  elasticache_subnets    = []
  intra_subnets          = []
  one_nat_gateway_per_az = false
  vpc_cidr               = "10.112.0.0/16"
}
```

Terraform cannot install modules from an OCI registry. With Terraform, reference the release tag of the development repository instead: `git::https://github.com/entigolabs/entigo-infralib.git//modules/aws/vpc?ref=v1.26.20`.

**ArgoCD Application**

A chart is at `<registry>/k8s/<chart>`. ArgoCD takes the registry path without `oci://` and the chart name in `chart` instead of a `path`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: 'external-dns-dev'
spec:
  destination:
    server: https://kubernetes.default.svc
    namespace: 'external-dns-dev'
  project: default
  sources:
    # was: repoURL https://github.com/entigolabs/entigo-infralib-release.git, path modules/k8s/external-dns
    - repoURL: 'public.ecr.aws/entigolabs/entigo-infralib-release/k8s'
      chart: 'external-dns'
      targetRevision: '1.26.20'
      helm:
        ignoreMissingValueFiles: true
        valueFiles:
          - 'values.yaml'
          - 'values-aws.yaml'
        values: |
          global:
              aws:
                  account: "XXXX"
                  clusterOIDC: oidc.eks.eu-north-1.amazonaws.com/id/XXXX
  syncPolicy:
    syncOptions:
      - CreateNamespace=true
      - RespectIgnoreDifferences=true
```

## License

Licensed under [AGPL-3.0](LICENSE.txt). For commercial licensing, contact [entigo.com](https://www.entigo.com).
