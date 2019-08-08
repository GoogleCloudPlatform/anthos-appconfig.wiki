# Use Cases

## Client-Service Access Control

Field `.services[].allowedClients[].name` can be used to allow intra-cluster clients (Pods with matching `app` labels) to call a given service. This functionality is provided by istio mixer rules.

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

## JWT Auth

Field `.auth.jwt` can be used to configure JWT ingress authentication. This functionality is provided by istio policies. Currently `firebase` and `google` types are supported:

### Firebase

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

```yaml
spec:
  auth:
    jwt:
      type: google
...
```

## Egress Restrictions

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
  - type: "http"
    hosts:
    - "api.github.com"
    - "*.googleapis.com"
...
```