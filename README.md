# Testkube Enterprise — AWS EKS Deployment

Configuration files for deploying [Testkube Enterprise](https://testkube.io/) on an existing **AWS EKS** cluster using Helm.

## Repository Structure

```
testkube-aws-deployment/
├── README.md                # This file
├── install.sh               # One-command install script
├── uninstall.sh             # Teardown script
├── validate.sh              # Template validation (dry-run + YAML lint)
├── values/
│   ├── base-values.yaml         # Core settings (domain, auth, storage, resources)
│   ├── aws-s3-storage.yaml      # Overlay: S3 + IRSA instead of MinIO
│   ├── aws-s3-pod-identity.yaml # Overlay: S3 + EKS Pod Identity instead of MinIO
│   ├── aws-ingress-alb.yaml     # Overlay: AWS ALB Ingress (optional)
│   └── production.yaml          # Overlay: Production-grade resources & HA
└── iam/
    ├── iam-policy-s3.json                # IAM policy for S3 access
    ├── iam-trust-policy-s3.json          # OIDC trust policy (IRSA)
    ├── iam-trust-policy-pod-identity.json # Trust policy (EKS Pod Identity)
    └── s3-cors-configuration.json        # S3 CORS rules for Dashboard
```

## Prerequisites

| Requirement | Version |
|---|---|
| Kubernetes (EKS) | 1.21+ |
| Helm | 3+ |
| kubectl | configured for target cluster |
| cert-manager *(recommended)* | 1.11+ |
| NGINX Ingress Controller *(recommended)* | 1.8+ |
| MongoDB Atlas | Atlas cluster reachable from the EKS VPC |

> **Important:** Use [kubernetes/ingress-nginx](https://artifacthub.io/packages/helm/ingress-nginx/ingress-nginx) — **not** `nginx/nginx-ingress` from NGINX Inc.

### EKS Cluster Sizing

- At least **3 nodes**
- At least **2 CPU cores** per node
- At least **8 GB RAM** per node

## Quick Start

### 1. Configure kubectl

```bash
aws eks update-kubeconfig --region <AWS_REGION> --name <EKS_CLUSTER_NAME>
```

### 2. Install Prerequisites (if not already present)

**cert-manager:**

```bash
helm repo add jetstack https://charts.jetstack.io
helm repo update
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace \
  --set crds.enabled=true
```

**NGINX Ingress Controller:**

```bash
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update
helm install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace
```

### 3. Create Required Secrets

**License key:**

```bash
kubectl create namespace testkube

kubectl create secret generic testkube-license \
  --from-literal=LICENSE_KEY=<YOUR_LICENSE_KEY> \
  -n testkube
```

**Master password** (for credentials encryption & runner token signing):

```bash
kubectl create secret generic testkube-master-password \
  --from-literal=password=$(openssl rand -base64 48) \
  -n testkube
```

> The master password **cannot be recovered** if lost. Store it securely.

### 4. Customize Values

Edit [`values/base-values.yaml`](values/base-values.yaml) and set at minimum:

- `global.domain` — your domain (e.g. `testkube.mycompany.com`)
- `dex.configTemplate.additionalConfig` — your identity provider connector
- `testkube-cloud-api.api.features.bootstrapAdmin` — admin email
- `global.mongo.dsn` — your MongoDB Atlas connection string when using external MongoDB

### 5. Deploy

**Basic install (MinIO for storage, NGINX Ingress):**

```bash
chmod +x install.sh
./install.sh
```

**With AWS S3 storage (IRSA):**

```bash
./install.sh --with-s3
```

**With AWS S3 storage (EKS Pod Identity):**

```bash
./install.sh --with-pod-identity
```

**Production with S3 (Pod Identity):**

```bash
./install.sh --with-pod-identity --production
```

**With AWS ALB instead of NGINX:**

```bash
./install.sh --with-pod-identity --with-alb --production
```

> **Note:** `--with-s3` (IRSA) and `--with-pod-identity` are mutually exclusive — use one or the other.

Or use Helm directly:

```bash
helm upgrade --install \
  --create-namespace \
  --namespace testkube \
  -f values/base-values.yaml \
  -f values/aws-s3-storage.yaml \
  -f values/production.yaml \
  testkube oci://us-east1-docker.pkg.dev/testkube-cloud-372110/testkube/testkube-enterprise
```

### 6. Verify

```bash
kubectl get pods -n testkube
kubectl get ingress -n testkube
```

## AWS S3 Configuration

Two authentication methods are supported for S3. Choose one:

| Method | Overlay file | When to use |
|---|---|---|
| **EKS Pod Identity** *(recommended)* | `aws-s3-pod-identity.yaml` | EKS 1.24+, simpler setup, no OIDC provider needed |
| **IRSA** | `aws-s3-storage.yaml` | EKS 1.21+, legacy clusters, or when Pod Identity Agent cannot be installed |

### Common Steps (both methods)

#### Create the S3 Bucket

```bash
aws s3 mb s3://<S3_BUCKET_NAME> --region <AWS_REGION>
```

#### Create the IAM Policy

Replace `<S3_BUCKET_NAME>` in `iam/iam-policy-s3.json`, then:

```bash
aws iam create-policy \
  --policy-name TestkubeS3Access \
  --policy-document file://iam/iam-policy-s3.json
```

#### Configure CORS on the Bucket

Replace `<your-dashboard-domain>` in `iam/s3-cors-configuration.json`, then:

```bash
aws s3api put-bucket-cors \
  --bucket <S3_BUCKET_NAME> \
  --cors-configuration file://iam/s3-cors-configuration.json
```

---

### Option A — EKS Pod Identity (recommended)

EKS Pod Identity is simpler than IRSA: no OIDC provider configuration, no service account annotations. The EKS Pod Identity Agent runs as a DaemonSet and injects credentials directly into pods.

**Requirements:** EKS 1.24+ with the **Amazon EKS Pod Identity Agent** addon installed.

Use this option when Testkube pods should access AWS services such as S3, or when MongoDB Atlas database users authenticate with AWS IAM (`authMechanism=MONGODB-AWS`).

#### Step 1 — Install the Pod Identity Agent addon (if not already present)

```bash
aws eks create-addon \
  --cluster-name <EKS_CLUSTER_NAME> \
  --addon-name eks-pod-identity-agent
```

Verify the addon is active:

```bash
aws eks describe-addon \
  --cluster-name <EKS_CLUSTER_NAME> \
  --addon-name eks-pod-identity-agent \
  --query 'addon.status' \
  --output text

kubectl get pods -n kube-system -l app.kubernetes.io/name=eks-pod-identity-agent
```

#### Step 2 — Create the IAM Role

The trust policy for Pod Identity is much simpler — it just trusts the `pods.eks.amazonaws.com` service:

```bash
aws iam create-role \
  --role-name TestkubeS3Role \
  --assume-role-policy-document file://iam/iam-trust-policy-pod-identity.json

aws iam attach-role-policy \
  --role-name TestkubeS3Role \
  --policy-arn arn:aws:iam::<AWS_ACCOUNT_ID>:policy/TestkubeS3Access
```

If the same role is also used for MongoDB Atlas AWS IAM authentication, configure a MongoDB Atlas database user for the role ARN. The AWS IAM role authenticates the pod to AWS; Atlas database roles still control what that identity can do inside MongoDB.

For Testkube migrations and runtime access, grant the Atlas database user at least:

- `readWrite` on the Testkube database
- `dbAdmin` on the Testkube database, or an equivalent custom role that allows index and collection modification commands such as `collMod`

#### Step 3 — Create Pod Identity Associations

Create one association per service account that needs AWS credentials:

```bash
# For the API service account
aws eks create-pod-identity-association \
  --cluster-name <EKS_CLUSTER_NAME> \
  --namespace testkube \
  --service-account testkube-enterprise-api \
  --role-arn arn:aws:iam::<AWS_ACCOUNT_ID>:role/TestkubeS3Role

# For the Worker service account
aws eks create-pod-identity-association \
  --cluster-name <EKS_CLUSTER_NAME> \
  --namespace testkube \
  --service-account testkube-worker-service \
  --role-arn arn:aws:iam::<AWS_ACCOUNT_ID>:role/TestkubeS3Role
```

Verify the associations:

```bash
aws eks list-pod-identity-associations \
  --cluster-name <EKS_CLUSTER_NAME> \
  --namespace testkube \
  --query 'associations[].{serviceAccount:serviceAccount,roleArn:roleArn,associationId:associationId}' \
  --output table
```

The service account names in the associations must match the Helm values. By default this overlay uses:

```yaml
testkube-cloud-api:
  serviceAccount:
    name: testkube-enterprise-api

testkube-worker-service:
  serviceAccount:
    name: testkube-worker-service
```

#### Step 4 — Update Values

Edit `values/aws-s3-pod-identity.yaml` and replace `<AWS_REGION>` and `<S3_BUCKET_NAME>`.

No service account annotations are needed — Pod Identity handles everything through the associations.

#### Step 5 — Deploy

```bash
./install.sh --with-pod-identity --production
```

#### Step 6 — Verify Pod Identity Inside the Cluster

After deployment, the API and worker pods should have Pod Identity environment variables injected:

```bash
kubectl -n testkube exec deploy/testkube-enterprise-api -- env | grep AWS_
kubectl -n testkube exec deploy/testkube-enterprise-worker-service -- env | grep AWS_
```

For EKS Pod Identity, expect variables similar to:

```text
AWS_CONTAINER_CREDENTIALS_FULL_URI=http://169.254.170.23/v1/credentials
AWS_CONTAINER_AUTHORIZATION_TOKEN_FILE=/var/run/secrets/pods.eks.amazonaws.com/serviceaccount/eks-pod-identity-token
AWS_REGION=<AWS_REGION>
```

If these variables are missing, check the Pod Identity addon, service account name, namespace, and association.

Test AWS credentials from the API service account:

```bash
kubectl -n testkube run aws-identity-test \
  --rm -i --restart=Never \
  --image=amazon/aws-cli:2 \
  --overrides='{"spec":{"serviceAccountName":"testkube-enterprise-api"}}' \
  -- sts get-caller-identity
```

The returned ARN should be the IAM role associated with the service account.

Test S3 access from the API service account:

```bash
kubectl -n testkube run s3-test \
  --rm -i --restart=Never \
  --image=amazon/aws-cli:2 \
  --overrides='{"spec":{"serviceAccountName":"testkube-enterprise-api"}}' \
  -- s3 ls s3://<S3_BUCKET_NAME>
```

### Option B — IRSA (IAM Roles for Service Accounts)

IRSA uses the cluster's OIDC provider to establish trust between Kubernetes service accounts and IAM roles.

#### Step 1 — Create the IAM Role with OIDC Trust Policy

Replace the placeholders in `iam/iam-trust-policy-s3.json`:
- `<AWS_ACCOUNT_ID>` — your AWS account ID
- `<AWS_REGION>` — your EKS cluster region
- `<EKS_CLUSTER_OIDC_ID>` — the OIDC provider ID (get it with `aws eks describe-cluster --name <CLUSTER> --query "cluster.identity.oidc.issuer" --output text | cut -d/ -f5`)

```bash
aws iam create-role \
  --role-name TestkubeS3Role \
  --assume-role-policy-document file://iam/iam-trust-policy-s3.json

aws iam attach-role-policy \
  --role-name TestkubeS3Role \
  --policy-arn arn:aws:iam::<AWS_ACCOUNT_ID>:policy/TestkubeS3Access
```

#### Step 2 — Update Values

Edit `values/aws-s3-storage.yaml` and replace:
- `<AWS_REGION>`, `<S3_BUCKET_NAME>`, `<AWS_ACCOUNT_ID>`, `<ROLE_NAME>`

#### Step 3 — Deploy

```bash
./install.sh --with-s3 --production
```

## MongoDB Atlas Configuration

Testkube Enterprise requires MongoDB for control-plane data. For AWS deployments, MongoDB Atlas can be reached either through public networking with Atlas IP access lists or through Atlas PrivateLink. PrivateLink is recommended for production.

### MongoDB Atlas Connection String

Set the MongoDB DSN in your values file:

```yaml
global:
  mongo:
    dsn: "mongodb+srv://<ATLAS_PRIVATE_ENDPOINT_HOST>/?authSource=%24external&authMechanism=MONGODB-AWS&connectTimeoutMS=30000&serverSelectionTimeoutMS=30000&socketTimeoutMS=30000&waitQueueTimeoutMS=30000"
```

If you need a database name other than the chart default, also override the chart's MongoDB database value for your deployment.

Use `authMechanism=MONGODB-AWS` when Atlas database users are mapped to AWS IAM roles. The role must be available to the pod through EKS Pod Identity or IRSA.

### Atlas PrivateLink Checks

If using Atlas PrivateLink, verify DNS from inside the `testkube` namespace:

```bash
kubectl -n testkube run dns-test \
  --rm -i --restart=Never \
  --image=busybox:1.36 \
  -- nslookup <ATLAS_PRIVATE_ENDPOINT_HOST>
```

The lookup must return private endpoint records. `NXDOMAIN` means the Atlas private endpoint DNS name is not resolvable from the cluster.

Verify TCP connectivity to the Atlas hosts and ports:

```bash
kubectl -n testkube run mongo-tcp-test \
  --rm -i --restart=Never \
  --image=nicolaka/netshoot \
  -- nc -vz <ATLAS_PRIVATE_ENDPOINT_HOST> 1024
```

Repeat for the Atlas ports shown in the private endpoint connection string.

### MongoDB AWS IAM Authentication Check

Run `mongosh` with the same service account used by the API:

```bash
kubectl -n testkube run mongosh-api-test \
  --rm -i --restart=Never \
  --image=mongodb/mongodb-community-server:8.0-ubi8 \
  --overrides='{"spec":{"serviceAccountName":"testkube-enterprise-api"}}' \
  --command -- bash -lc \
  'mongosh "mongodb+srv://<ATLAS_PRIVATE_ENDPOINT_HOST>/?authSource=%24external&authMechanism=MONGODB-AWS&connectTimeoutMS=30000&serverSelectionTimeoutMS=30000&socketTimeoutMS=30000&waitQueueTimeoutMS=30000" --eval "db.runCommand({ ping: 1 })"'
```

Expected result:

```text
{ ok: 1 }
```

Repeat the same test with `serviceAccountName` set to `testkube-worker-service` if worker pods also connect to MongoDB Atlas.

If authentication succeeds but migrations fail with `not authorized ... collMod`, update the Atlas database user's roles. That error means the AWS identity authenticated successfully, but Atlas did not grant enough MongoDB privileges for schema/index migration.

## DNS Setup

Create DNS records pointing to your ingress load balancer:

| Record | Target |
|---|---|
| `dashboard.<domain>` | Ingress LB |
| `api.<domain>` | Ingress LB |
| `agent.<domain>` | Ingress LB |
| `websockets.<domain>` | Ingress LB |
| `storage.<domain>` | Ingress LB |

Get the load balancer address:

```bash
kubectl get svc -n ingress-nginx ingress-nginx-controller -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

## Validation (Without Deploying)

Run template validation to check for YAML errors without touching the cluster:

```bash
chmod +x validate.sh
./validate.sh --with-s3 --production
```

## Uninstall

```bash
chmod +x uninstall.sh
./uninstall.sh
```

## Configuration Reference

### Value File Layering

Files are merged left-to-right (last wins):

```
base-values.yaml → aws-s3-storage.yaml → aws-ingress-alb.yaml → production.yaml
```

### Key Configuration Parameters

| Parameter | Description | Default |
|---|---|---|
| `global.domain` | Base domain for all services | `testkube.example.com` |
| `global.enterpriseLicenseSecretRef` | K8s secret with license key | `testkube-license` |
| `global.credentials.masterPassword.secretKeyRef` | K8s secret with master password | `testkube-master-password` |
| `global.ingress.enabled` | Enable Ingress resources | `true` |
| `global.storage.endpoint` | Storage endpoint (blank = MinIO) | `""` |
| `global.storage.region` | AWS region for S3 | — |
| `global.storage.outputsBucket` | S3 bucket name | `testkube-artifacts` |
| `minio.enabled` | Deploy in-cluster MinIO | `true` |

## Troubleshooting

**Pods not starting:**
```bash
kubectl describe pod <pod-name> -n testkube
kubectl logs <pod-name> -n testkube
```

**gRPC connection issues:**
- Ensure HTTP/2 is supported end-to-end (NGINX Ingress supports this by default)
- If using ALB, verify the target group protocol settings

**S3 permission errors:**
- **Pod Identity:** Verify the addon is running: `kubectl get ds -n kube-system eks-pod-identity-agent`
- **Pod Identity:** Check associations: `aws eks list-pod-identity-associations --cluster-name <CLUSTER> --namespace testkube`
- **Pod Identity:** Verify credentials are injected: `kubectl -n testkube exec deploy/testkube-enterprise-api -- env | grep AWS_CONTAINER`
- **Pod Identity:** Verify role assumption from a pod: run `aws sts get-caller-identity` using the `amazon/aws-cli` test pod shown above
- **IRSA:** Verify annotation on the service account: `kubectl get sa testkube-enterprise-api -n testkube -o yaml`
- **IRSA:** Check the trust policy OIDC ID matches your cluster
- Ensure `accessKeyId` and `secretAccessKey` are set to `""` (empty string, not omitted)

**MongoDB Atlas connection errors:**
- `lookup ... no such host` or `NXDOMAIN`: verify the Atlas PrivateLink DNS name and VPC DNS settings from inside the cluster
- `server selection error` or timeout: verify PrivateLink endpoint status, security groups, subnet routing, and Atlas endpoint approval
- `NoCredentialProviders` with `MONGODB-AWS`: verify Pod Identity or IRSA credentials are injected into the pod
- `NoCredentialProviders` even though Pod Identity variables are injected: verify the Testkube image supports EKS Pod Identity for MongoDB AWS IAM authentication
- `not authorized ... collMod`: grant the Atlas database user migration privileges such as `dbAdmin` on the Testkube database

**License issues:**
```bash
kubectl get secret testkube-license -n testkube -o jsonpath='{.data.LICENSE_KEY}' | base64 -d
```
