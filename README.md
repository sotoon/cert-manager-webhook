# Sotoon Cert Manager Webhook

Cert manager issuer webhook for Sotoon DNS, forked from [Here](https://github.com/cert-manager/webhook-example).

## Installation

### Public (GitHub Container Registry)

```bash
helm install cert-manager-webhook oci://ghcr.io/sotoon/cert-manager-webhook/helm \
  --namespace cert-manager \
  --version 1.3.20 \
  --set image.repository=ghcr.io/sotoon/cert-manager-webhook \
  --set image.tag=<git-tag>
```

The image is `ghcr.io/sotoon/cert-manager-webhook` (git tag). The chart is a separate GHCR package at `ghcr.io/sotoon/cert-manager-webhook/helm` (Helm chart version).


### Pod Security

By default the chart sets no security context. To run under the Pod Security Standard `restricted`, listen on an unprivileged port and set the security context (see the example in `values.yaml`):

```yaml
securePort: 8443
podSecurityContext:
  runAsNonRoot: true
  runAsUser: 65532
  runAsGroup: 65532
  seccompProfile:
    type: RuntimeDefault
securityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop: ["ALL"]
```

## Custom nameservers

DNS-01 challenges work with domains delegated to custom nameservers that serve the
Sotoon DNS zone. The webhook discovers the authoritative zone from DNS and patches
only its TXT records. It preserves `spec.nameserverPair`, including when that field
is newer than the webhook's vendored DomainZone types. The DomainZone must have
status `OK` or `QuickCDN Error` before a challenge can be presented or cleaned up.

The platform CNAME suffixes include `ns.sotoon53.ir`. When presenting a challenge,
a CNAME at the challenge name must point to an accepted platform suffix. CleanUp
can remove an existing TXT value after a CNAME changes. Configure additional
platform aliases with `AUTHORITATIVE_DNS_SUFFIXES` when needed. This setting
replaces the default suffix list.

## Example

### In-Cluster Mode

```yaml
# Create an issuer
apiVersion: cert-manager.io/v1
kind: Issuer
metadata:
  name: letsencrypt
  namespace: delivery-test
spec:
  acme:
    server: https://acme-v02.api.letsencrypt.org/directory
    email: "info@sotoon.ir"
    privateKeySecretRef:
      name: test-private-key
    solvers:
      - dns01:
          webhook:
            groupName: "acme.sotoon.ir"
            solverName: sotoon
            config:
              namespace: delivery-test
              inCluster: true
---
# Create a Certificate
apiVersion: cert-manager.io/v1
kind: Certificate
metadata:
  name: test-sub-acutulus-ir
  namespace: delivery-test
spec:
  dnsNames:
    - "test.sub.acutulus.ir"
    - "*.test.sub.acutulus.ir"
  issuerRef:
    name: letsencrypt
  secretName: test-sub-acutulus-ir-tls
```

### When InCluster is false

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: <name>
spec:
  acme:
    email: <their-own-email>
    preferredChain: ""
    privateKeySecretRef:
      name: <name of secret>
    server: https://acme-v02.api.letsencrypt.org/directory
    solvers:
      - dns01:
          webhook:
            groupName: acme.sotoon.ir
            solverName: sotoon
            config:
              apiTokenSecretRef:
                key: <key>
                name: <apiTokenSecretRef>
              endpoint: https://api.sotoon.ir/delivery/v2.1-kube
              inCluster: false
              namespace: <namespace in cdn>

```

### Air-Gapped Environments

For air-gapped Kubernetes clusters with access only to specific internal DNS resolvers, enable `usePublicResolver`:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: <name>
spec:
  acme:
    email: <their-own-email>
    preferredChain: ""
    privateKeySecretRef:
      name: <name of secret>
    server: https://acme-v02.api.letsencrypt.org/directory
    solvers:
      - dns01:
          webhook:
            groupName: acme.sotoon.ir
            solverName: sotoon
            config:
              apiTokenSecretRef:
                key: <key>
                name: <apiTokenSecretRef>
              endpoint: https://api.sotoon.ir/delivery/v2.1-kube
              inCluster: false
              namespace: <namespace in cdn>
              usePublicResolver: true  # Query configured nameservers directly
```

Then configure the DNS resolver via Helm values:

```yaml
# values.yaml
nameServers:
  - 10.0.0.5
  - 10.0.0.6
```

Or via Helm install command:

```bash
helm install cert-manager-webhook \
  oci://ghcr.io/sotoon/cert-manager-webhook/helm\
  --namespace cert-manager \
  --version 1.3.20 \
  --set "nameServers[0]=10.0.0.5" \
  --set "nameServers[1]=10.0.0.6"
```

**Note:** When `usePublicResolver` is not set (defaults to `false`), the webhook recursively queries from root nameservers for backward compatibility.

For more information [read this doc](./docs/cert-manager-webhook.md).
