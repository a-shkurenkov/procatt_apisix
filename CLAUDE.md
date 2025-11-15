# CLAUDE.md - AI Assistant Guide for procatt_apisix

## Project Overview

This repository contains an Infrastructure-as-Code (IaC) project that deploys a complete API gateway stack on Yandex Cloud using:
- **Apache APISIX** - Cloud-native API Gateway
- **Prometheus Stack** - Monitoring and metrics collection
- **Demo API** - Sample REST API for testing

The deployment is automated using Terraform for infrastructure provisioning and Ansible for Kubernetes resource configuration.

## Technology Stack

### Infrastructure
- **Cloud Provider**: Yandex Cloud
- **Container Orchestration**: Kubernetes (Managed Kubernetes Service)
- **IaC Tool**: Terraform (~> 0.9)
- **Configuration Management**: Ansible with kubernetes.core module

### Application Stack
- **API Gateway**: Apache APISIX (deployed via Helm)
- **Ingress Controller**: APISIX Ingress Controller
- **Monitoring**: Prometheus + kube-prometheus-stack (deployed via Helm)
- **Demo Application**: go-rest-api (chentex/go-rest-api)

### Key Tools Required
- Terraform
- Ansible
- kubectl
- Helm
- Yandex Cloud CLI (yc)

## Repository Structure

```
procatt_apisix/
├── README.md                    # User-facing deployment documentation
├── LICENSE                      # MIT License
├── up.sh                        # Main deployment script (Terraform + Ansible)
├── down.sh                      # Teardown script (Terraform destroy)
├── terraform/                   # Infrastructure provisioning
│   ├── main.tf                  # Provider configuration (Yandex Cloud)
│   ├── variables.tf             # Variable declarations
│   ├── kubernetes.tf            # K8s cluster and node group resources
│   ├── network.tf               # VPC network and subnets (3 zones)
│   └── service-accounts.tf     # IAM service accounts and bindings
└── ansible/                     # Kubernetes application deployment
    ├── base.yml                 # Main playbook (runs all roles)
    └── roles/
        ├── prometheus/          # Prometheus monitoring stack
        │   └── tasks/main.yml
        ├── apisix/              # APISIX API Gateway
        │   ├── tasks/main.yml
        │   └── files/
        │       ├── values.yaml              # Helm values for APISIX
        │       ├── config.yaml              # ApisixClusterConfig
        │       ├── monitor.yaml             # ServiceMonitor resources
        │       └── prometheus-route.yaml    # Route to Prometheus UI
        └── app/                 # Demo REST API application
            ├── tasks/main.yml
            └── files/
                ├── deployment.yaml          # K8s Deployment
                ├── service.yaml             # K8s Service
                └── api-route.yaml           # ApisixRoute resource
```

## Architecture Components

### 1. Infrastructure Layer (Terraform)

#### Network Configuration (`network.tf`)
- **VPC**: Single internal network (`10.200.0.0/16` range)
- **Subnets**: Three availability zones
  - `internal-a`: ru-central1-a (10.200.0.0/16)
  - `internal-b`: ru-central1-b (10.201.0.0/16)
  - `internal-c`: ru-central1-c (10.202.0.0/16)

#### Kubernetes Cluster (`kubernetes.tf`)
- **Cluster Name**: kub-test
- **Kubernetes Version**: 1.27 (configurable via `yc_k8s_ver`)
- **Master**: Zonal master in ru-central1-a with public IP
- **Network Policy**: CALICO
- **Release Channel**: RAPID
- **Node Group**: Auto-scaling (min: 1, initial: 2, max: 3)
  - Platform: standard-v1
  - Resources: 2 cores, 2GB RAM, 20% core fraction
  - Disk: 30GB network-hdd
  - Runtime: containerd
  - Preemptible: false

#### Service Accounts (`service-accounts.tf`)
- `docker-registry`: For container registry access (container-registry.images.pusher)
- `instances-editor`: For VM management (editor role)

### 2. Application Layer (Ansible)

#### Deployment Order
1. **Prometheus** (monitoring namespace)
2. **APISIX** (ingress-apisix namespace)
3. **Demo App** (default namespace)

#### Prometheus Role
- Deploys `kube-prometheus-stack` via Helm
- Namespace: `monitoring`
- Creates ServiceMonitor resources for APISIX components

#### APISIX Role
- Deploys APISIX API Gateway via Helm
- Service Type: LoadBalancer (external access)
- SSL Enabled: Yes
- Prometheus Metrics: Enabled (export on /metrics)
- Ingress Controller: Enabled
- Creates routes for:
  - Prometheus UI (test.prometheus.org)
  - API endpoints (test.api.org)

#### App Role
- Deploys go-rest-api demo application
- 2 replicas for high availability
- Exposes via ClusterIP service on port 80
- Routes configured through APISIX

## Key Configuration Files

### `terraform/variables.tf`
- **yc_cred**: Yandex Cloud credentials (token, cloud_id, folder_id)
- **yc_region**: Default region (ru-central1-a)
- **yc_k8s_ver**: Kubernetes version (1.27)

**Important**: Requires `terraform/terraform.tfvars` with actual credentials

### `ansible/roles/apisix/files/values.yaml`
Configures APISIX with 70+ plugins including:
- Authentication: basic-auth, jwt-auth, key-auth, openid-connect
- Security: ip-restriction, cors, rate limiting
- Observability: prometheus, zipkin, logging plugins
- Traffic Management: proxy-rewrite, traffic-split, load balancing

### `ansible/roles/apisix/files/monitor.yaml`
ServiceMonitor resources for Prometheus to scrape:
- APISIX metrics (port: prometheus)
- Ingress Controller metrics (port: http)

### `ansible/roles/app/files/api-route.yaml`
ApisixRoute CRD defining:
- Host: test.api.org
- Paths: /*
- Backend: dummy-api-svc:80

## Development Workflows

### Standard Deployment Flow

1. **Setup Credentials**
   ```bash
   # Create terraform/terraform.tfvars with Yandex Cloud credentials
   ```

2. **Deploy Infrastructure & Applications**
   ```bash
   ./up.sh
   # This script:
   # 1. Runs terraform init & apply
   # 2. Imports kubectl config from Yandex Cloud
   # 3. Runs ansible-playbook to deploy K8s resources
   ```

3. **Verify Deployment**
   ```bash
   kubectl -n ingress-apisix get service apisix-gateway
   # Get LoadBalancer external IP
   ```

4. **Test API**
   ```bash
   curl -H 'Host: test.api.org' http://<LB_IP>/test
   ```

5. **Teardown**
   ```bash
   ./down.sh
   # Runs terraform destroy
   ```

### Working with Infrastructure

#### Modifying Terraform Resources
- All Terraform files are in `terraform/` directory
- State is managed locally (no remote backend configured)
- Always run from `terraform/` directory or use wrapper scripts

#### Common Terraform Operations
```bash
cd terraform/
terraform plan              # Preview changes
terraform apply             # Apply changes
terraform destroy          # Destroy infrastructure
terraform state list       # List resources in state
```

### Working with Kubernetes Resources

#### Modifying Ansible Roles
- Roles are idempotent - safe to re-run
- Each role has `tasks/main.yml` and optional `files/` directory
- Kubernetes manifests are in `files/` subdirectories

#### Re-deploying Specific Components
```bash
cd ansible/
# Deploy all roles
ansible-playbook base.yml

# Deploy specific role (requires tagging implementation)
# Currently not implemented - would need tags added to base.yml
```

#### Direct Kubectl Operations
```bash
# After running up.sh, kubectl is configured automatically
kubectl get pods -A                          # View all pods
kubectl -n ingress-apisix logs <pod-name>   # View logs
kubectl -n monitoring get servicemonitor    # Check monitoring
```

## Key Conventions and Best Practices

### Terraform Conventions

1. **Resource Naming**
   - Use descriptive names with hyphens: `kub-test`, `internal-a`
   - Service accounts use role-based names: `docker-registry`, `instances-editor`

2. **Variable Management**
   - Sensitive data goes in `terraform.tfvars` (gitignored)
   - Defaults in `variables.tf`
   - No hardcoded credentials in .tf files

3. **Dependencies**
   - Explicit `depends_on` for IAM bindings
   - Service accounts created before cluster resources

### Ansible Conventions

1. **File Organization**
   - Tasks in `tasks/main.yml`
   - Static files in `files/`
   - Use `lookup('file', 'filename.yaml')` for templating

2. **Namespace Management**
   - Always specify namespace explicitly
   - Use `create_namespace: true` for Helm deployments

3. **Kubernetes Module Usage**
   - `kubernetes.core.helm` for Helm charts
   - `kubernetes.core.helm_repository` for repo management
   - `kubernetes.core.k8s` for raw manifests

### Kubernetes Resource Conventions

1. **Labels**
   - Standard labels: `app.kubernetes.io/name`
   - ServiceMonitor requires `release: prometheus-stack` label

2. **Routes**
   - Use ApisixRoute CRD (apisix.apache.org/v2)
   - Always specify hosts for routing
   - Backend references use serviceName + servicePort

3. **Services**
   - APISIX gateway: LoadBalancer type (external access)
   - Internal services: ClusterIP type
   - Named ports for clarity (e.g., `api-port`, `prometheus`)

## Common AI Assistant Tasks

### 1. Adding a New API Route

When adding a new route to APISIX:

**File**: `ansible/roles/apisix/files/<new-route>.yaml`

```yaml
apiVersion: apisix.apache.org/v2
kind: ApisixRoute
metadata:
  name: <route-name>
spec:
  http:
  - name: <route-name>
    match:
      hosts:
      - <hostname>
      paths:
      - <path-pattern>
    backends:
    - serviceName: <service-name>
      servicePort: <port>
```

**Task**: Add deployment step in `ansible/roles/apisix/tasks/main.yml`

### 2. Modifying Kubernetes Resources

**Pattern**:
1. Modify YAML file in appropriate `ansible/roles/*/files/` directory
2. Re-run ansible playbook to apply changes
3. Kubernetes resources are updated (not recreated unless necessary)

### 3. Changing Infrastructure

**Pattern**:
1. Modify Terraform file in `terraform/` directory
2. Run `terraform plan` to preview changes
3. Run `terraform apply` to apply changes
4. Note: Some changes may require resource recreation

### 4. Scaling the Application

**Node Group Scaling**: Edit `terraform/kubernetes.tf`
```hcl
scale_policy {
  auto_scale {
    initial = 2
    min     = 1    # Modify these values
    max     = 3
  }
}
```

**Application Replicas**: Edit `ansible/roles/app/files/deployment.yaml`
```yaml
spec:
  replicas: 2  # Change this value
```

### 5. Adding APISIX Plugins

**File**: `ansible/roles/apisix/files/values.yaml`

Add plugin to `apisix.plugins` list, then configure plugin-specific settings if needed.

### 6. Debugging Deployments

**Terraform Issues**:
```bash
cd terraform/
terraform show                    # View current state
terraform refresh                 # Sync state with reality
terraform state show <resource>   # Inspect specific resource
```

**Ansible Issues**:
```bash
cd ansible/
ansible-playbook base.yml -v     # Verbose output
ansible-playbook base.yml --check # Dry run
```

**Kubernetes Issues**:
```bash
kubectl get events -A --sort-by='.lastTimestamp'
kubectl describe <resource> -n <namespace>
kubectl logs <pod> -n <namespace>
```

## Important Notes and Warnings

### Security Considerations

1. **Credentials Management**
   - NEVER commit `terraform.tfvars` to git
   - Yandex Cloud tokens should be treated as sensitive
   - Service account keys should be rotated regularly

2. **Network Exposure**
   - Kubernetes master has public IP (necessary for management)
   - LoadBalancer exposes APISIX to internet
   - Production deployments should add authentication/authorization

3. **RBAC**
   - Service account `instances-editor` has `editor` role (broad permissions)
   - Consider principle of least privilege for production

### Cost Considerations

1. **Auto-scaling**: Cluster can scale from 1-3 nodes
2. **LoadBalancer**: Incurs additional costs in Yandex Cloud
3. **Disk**: 30GB per node
4. **Preemptible**: Set to `false` (more expensive but stable)

### State Management

1. **Terraform State**: Stored locally in `terraform/terraform.tfstate`
   - Not recommended for team environments
   - Consider remote state backend for production
   - State file contains sensitive information

2. **Kubernetes State**: Managed by Kubernetes API server
   - Helm releases tracked in cluster
   - Ansible re-applies manifests (idempotent)

### Known Limitations

1. **Single Region**: Deployment limited to ru-central1-a
2. **No TLS Termination**: APISIX SSL enabled but certificates not configured
3. **No CI/CD**: Manual deployment via shell scripts
4. **No Backup Strategy**: No automated backups configured
5. **Monitoring Limits**: Basic Prometheus setup without alerting rules

### Troubleshooting Common Issues

**Issue**: `terraform apply` fails with authentication error
- **Solution**: Verify `terraform.tfvars` has correct credentials
- **Check**: `yc config list` to verify CLI access

**Issue**: `ansible-playbook` fails with connection error
- **Solution**: Ensure `up.sh` completed terraform phase
- **Check**: `kubectl get nodes` verifies cluster access

**Issue**: Cannot access LoadBalancer
- **Solution**: Check security groups/firewall rules in Yandex Cloud
- **Check**: `kubectl -n ingress-apisix get svc apisix-gateway`

**Issue**: Routes not working
- **Solution**: Verify ApisixRoute resources deployed
- **Check**: `kubectl get apisixroute -A`

## Testing Strategy

### Manual Testing Steps

1. **Infrastructure Verification**
   ```bash
   kubectl get nodes                 # Nodes healthy?
   kubectl get pods -A               # All pods running?
   ```

2. **APISIX Gateway Testing**
   ```bash
   LB_IP=$(kubectl -n ingress-apisix get svc apisix-gateway -o jsonpath='{.status.loadBalancer.ingress[0].ip}')
   curl -H 'Host: test.api.org' http://$LB_IP/test
   ```

3. **Prometheus Monitoring**
   ```bash
   # Add to /etc/hosts: <LB_IP> test.prometheus.org
   curl http://test.prometheus.org  # Should redirect to Prometheus UI
   ```

4. **Metrics Collection**
   ```bash
   kubectl -n monitoring get servicemonitor
   # Verify apisix-monitor and ingress-apisix-monitor exist
   ```

## File Reference

### Root Directory
- `up.sh` - Deploy script (Terraform + Ansible)
- `down.sh` - Destroy script (Terraform only)
- `README.md` - User documentation
- `LICENSE` - MIT License
- `CLAUDE.md` - This file

### Terraform Files
- `main.tf` - Provider configuration
- `variables.tf` - Variable declarations
- `kubernetes.tf` - K8s cluster and node group
- `network.tf` - VPC and subnets
- `service-accounts.tf` - IAM configuration
- `terraform.tfvars` - **Credentials (gitignored, must create)**

### Ansible Files
- `base.yml` - Main playbook
- `roles/prometheus/tasks/main.yml` - Prometheus deployment
- `roles/apisix/tasks/main.yml` - APISIX deployment
- `roles/apisix/files/values.yaml` - APISIX Helm values
- `roles/apisix/files/config.yaml` - ApisixClusterConfig
- `roles/apisix/files/monitor.yaml` - ServiceMonitor resources
- `roles/apisix/files/prometheus-route.yaml` - Route to Prometheus
- `roles/app/tasks/main.yml` - Demo app deployment
- `roles/app/files/deployment.yaml` - App deployment manifest
- `roles/app/files/service.yaml` - App service manifest
- `roles/app/files/api-route.yaml` - Route to demo app

## Version Information

- **Terraform Yandex Provider**: ~> 0.9
- **Kubernetes Version**: 1.27
- **APISIX**: Latest (via Helm chart)
- **Prometheus Stack**: Latest kube-prometheus-stack
- **Demo App**: chentex/go-rest-api

## Additional Resources

- [APISIX Documentation](https://apisix.apache.org/docs/)
- [Yandex Cloud Kubernetes](https://cloud.yandex.ru/docs/managed-kubernetes/)
- [Terraform Yandex Provider](https://registry.terraform.io/providers/yandex-cloud/yandex/latest/docs)
- [Ansible Kubernetes Module](https://docs.ansible.com/ansible/latest/collections/kubernetes/core/)

---

**Last Updated**: 2025-11-15
**Maintained By**: AI Assistant (Claude)
**Project Owner**: Alexander Shkurenkov
