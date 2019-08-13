The app config custom resource expands high level configuration options into multiple sub-resources (often istio resources).

# 1. Client-Service Access Control

Client whitelisting can be done via the `.services[].allowedClients` field. Whitelisting controls which intra-cluster clients (Pods with matching `app` labels) can call a given service. This functionality is provided by istio mixer rules when istio is enabled and is controlled by kubernetes network policies otherwise.

When istio is not enabled, a required deny-all NetworkPolicy must be applied separately:

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
spec:
  podSelector: {}
  policyTypes:
  - Ingress
```

This network policy denies all inbound traffic to all pods by default. Note that applying this to an existing cluster without allow-policies will most likely cause issues with existing application communication. Read more about network policies [here](https://kubernetes.io/docs/concepts/services-networking/network-policies/#default-deny-all-ingress-traffic).

### Example

```yaml
spec:
  services:
  - name: orders-api
    ...
    allowedClients:
    - name: orders-app          # Allow clients from the same namespace with label=orders-app
    - name: etl/orders-importer # Allow clients from namespace=etl & label=orders-importer
    ...
```

### Example Generated Resources

#### With Istio Enabled

<details><summary>Istio Instance</summary>

https://istio.io/docs/reference/config/policy-and-telemetry/istio.policy.v1beta1/#Instance

```yaml
apiVersion: config.istio.io/v1alpha2
kind: instance
metadata:
  name: myapp-allowed-istio-applabel
  ...
spec:
  compiledTemplate: listentry
  params:
    value: source.namespace + "/" + source.labels["app"]
```

</details>
<details><summary>Istio Handler</summary>

https://istio.io/docs/reference/config/policy-and-telemetry/istio.policy.v1beta1/#Handler

```yaml
apiVersion: config.istio.io/v1alpha2
kind: handler
metadata:
  name: myapp--orders-api
  ...
spec:
  compiledAdapter: listchecker
  params:
    blacklist: false
    cachingInterval: 10s
    overrides:
    - my-namespace/orders-app
    - etl/orders-importer
```

</details>
<details><summary>Istio Rule</summary>

https://istio.io/docs/reference/config/policy-and-telemetry/istio.policy.v1beta1/#Rule

```yaml
apiVersion: config.istio.io/v1alpha2
kind: rule
metadata:
  ...
spec:
  actions:
  - handler: myapp--orders-api
    instances:
    - myapp-allowed-istio-applabel
  match: destination.labels["app"] == "orders-api"
```

</details>

#### Without Istio Enabled

<details><summary>Kubernetes NetworkPolicy</summary>

https://kubernetes.io/docs/concepts/services-networking/network-policies/

```yaml
apiVersion: extensions/v1beta1
kind: NetworkPolicy
metadata:
  ...
spec:
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: orders-app
    - podSelector:
        matchLabels:
          app: orders-importer
  podSelector:
    matchLabels:
      app: orders-api
  policyTypes:
  - Ingress
```

</details>

# 2. JWT Authentication (istio only)

Field `.auth.jwt` can be used to configure JWT ingress authentication. This functionality is provided by istio policies. Currently `firebase` and `google` JWT sources are supported:

### Firebase

Validates JWTs signed by firebase for a given project (required).

```yaml
spec:
  auth:
    jwt:
      type: firebase
      params:
        project: my-firebase-project
...
```

### Google

Validates JWTs signed by Google (does not require a project id).

```yaml
spec:
  auth:
    jwt:
      type: google
...
```

### Example Generated Resources

<details><summary>Istio Policy (firebase)</summary>

https://istio.io/docs/reference/config/istio.authentication.v1alpha1/#Policy

```yaml
apiVersion: authentication.istio.io/v1alpha1
kind: Policy
metadata:
  ...
spec:
  origins:
  - jwt:
      issuer: https://securetoken.google.com/my-firebase-project
      jwksUri: https://www.googleapis.com/service_accounts/v1/jwk/securetoken@system.gserviceaccount.com
  peers:
  - mtls: {}
  principalBinding: USE_ORIGIN
  targets:
  - name: tasks-api
```

</details>

# 3. Egress Restrictions (istio only)

Field `.allowedEgress` can be used to control outbound connections that services can make. This functionality is provided by istio service entries.

The following types are currently supported (to-be configurable):

| type  | ports          |
|-------|----------------|
| http  | 80             |
| https | 443            |
| kafka | 9092,8082,2181 |

```yaml
spec:
  allowedEgress:
  - type: http
    hosts:
    - api.github.com
    - "*.googleapis.com"
...
```

### Example Generated Resources

<details><summary>Istio ServiceEntry</summary>

https://istio.io/docs/reference/config/networking/v1alpha3/service-entry/

```yaml
apiVersion: networking.istio.io/v1alpha3
kind: ServiceEntry
metadata:
  ...
spec:
  hosts:
  - api.github.com
  - "*.googleapis.com"
  location: MESH_EXTERNAL
  ports:
  - number: 443
    name: https
    protocol: HTTPS
  resolution: NONE
  exportTo:
  - "."
```

</details>

# 4. GCP Secret Injection

The field `.auth.gcpAccess` can be used to inject GCP access tokens into containers. This is accomplished via a mutating webhook that adds init & sidecar containers to pods on creation. Two mechanisms are supported: native kubernetes secrets and vault-issued secrets.

### Kubernetes Secrets

Native kubernetes secrets can be used to store access tokens instead of vault. 

```yaml
spec:
  auth:
    gcpAccess:
      accessType: secret
      secretInfo:
        name: my-secret-name # This secret must exist in appconfigmgrv2-system namespace.
...
```

In this case, an admin would upload a service account `key.json` file as a kubernetes secret to the `appconfigmgrv2-system` namespace and point to it via the `.secretInfo.name` field (above). This secret is then copied into the app config namespace by the controller and injected into pods in that namespace.

```yaml
apiVersion: v1
kind: Secret
type: Opaque
data:
  key.json: ...
metadata:
  name: my-secret-name
  namespace: appconfigmgrv2-system
```

### Vault

Vault can be configured to dynamically provision GCP access tokens.

```yaml
spec:
  auth:
    gcpAccess:
      accessType: vault
      vaultInfo:
        serviceAccount: my-service-account
        path: my-path
        roleset: my-roleset
...
```

This is done by using a ConfigMap named `vault` (within the `appconfigmgrv2-system` namespace) to point to a separately managed vault server with the following fields defined: `vault-addr`, `vault-cluster`, `gcp-vault-path`.

The vault server must also be setup with the [Kubernetes Auth Method](https://www.vaultproject.io/docs/auth/kubernetes.html).
