# OpenShift GitOps - ELK Stack

GitOps-managed ELK (Elasticsearch, Logstash, Kibana) stack for OpenShift, deployed via ArgoCD.

## Repository Structure

```
.
├── bootstrap/                    # Root ArgoCD Application (App of Apps)
├── apps/
│   ├── namespaces/              # Namespace definitions
│   ├── elasticsearch/           # Elasticsearch cluster
│   ├── kibana/                  # Kibana dashboard
│   ├── logstash/                # Logstash pipeline
│   └── network-policies/        # Security policies
├── overlays/
│   ├── dev/                     # Dev environment overrides
│   └── prod/                    # Prod environment overrides
└── .github/workflows/           # CI validation
```

## Quick Start

### 1. Install OpenShift GitOps Operator

```bash
oc apply -f - <<EOF
apiVersion: operators.coreos.com/v1alpha1
kind: Subscription
metadata:
  name: openshift-gitops-operator
  namespace: openshift-operators
spec:
  channel: latest
  installPlanApproval: Automatic
  name: openshift-gitops-operator
  source: redhat-operators
  sourceNamespace: openshift-marketplace
EOF
```

### 2. Apply the Bootstrap Application

```bash
oc apply -f bootstrap/app-of-apps.yaml
```

This creates the root ArgoCD Application that manages all other applications.

### 3. Access ArgoCD Console

```bash
# Get the route
oc get route openshift-gitops-server -n openshift-gitops

# Get admin password
oc get secret openshift-gitops-cluster -n openshift-gitops -o jsonpath='{.data.admin\.password}' | base64 -d
```

### 4. Verify Deployments

```bash
# Check all applications
oc get applications -n openshift-gitops

# Check pods
oc get pods -n elastic

# Check Elasticsearch health
oc exec -it elasticsearch-0 -n elastic -- curl -s http://localhost:9200/_cluster/health
```

## Environment Overrides

### Development
```bash
oc apply -k overlays/dev/
```

### Production
```bash
oc apply -k overlays/prod/
```

## Components

| Component | Version | Replicas (Dev) | Replicas (Prod) |
|-----------|---------|----------------|-----------------|
| Elasticsearch | 8.15.0 | 1 | 3 |
| Kibana | 8.15.0 | 1 | 2 |
| Logstash | 8.15.0 | 1 | 2 |

## Security

- NetworkPolicies restrict inter-pod traffic
- ServiceAccounts with minimal RBAC
- Resource quotas and limits defined
- Non-root container execution

## Contributing

1. Fork the repository
2. Create a feature branch
3. Submit a PR

All YAML is validated via GitHub Actions before merge.
