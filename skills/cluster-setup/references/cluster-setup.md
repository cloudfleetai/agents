# Cluster Setup — Detailed Reference

## Cluster Creation

### Fetch Available Options

Always fetch available regions, versions, and tiers from the user's organization before creating a cluster:

```bash
cloudfleet organization describe -o json -q 'quota.{regions: regions, versions: versions, tiers: cluster_tiers}'
```

`versions` entries carry `id` and `label`; pass the `id`. Use these values — never hardcode them. The rest of `quota` is cluster and fleet counts, which cluster creation does not need.

Empty or missing lists mean the organization has no billing address or payment method: quota is only set once billing is complete. Nothing can be created until that is resolved in the console.

### CLI Command

Write commands take named flags for top-level scalar fields, a YAML or JSON document via `-f <file>` (or `-f -` for stdin), or both, with flags layered on the document as overrides.

Read commands accept `-o auto|json|yaml|table` and a `-q` JMESPath projection. Pass `-o json` so output does not depend on a pinned profile default.

```bash
cloudfleet clusters create --name production-cluster --tier basic --region europe-central-1a
```

```bash
cloudfleet clusters create -f - <<EOF
name: production-cluster
tier: <tier from quota.cluster_tiers>
region: <region from quota.regions>
version_channel: <version id from quota.versions>
EOF
```

Create returns the new cluster ID as a bare JSON string.

### Parameters

| Field             | Required | Description                                                                                                                                                                                                        |
| ----------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `name`            | Yes      | Cluster name (1-63 chars)                                                                                                                                                                                          |
| `tier`            | Yes      | From `quota.cluster_tiers`                                                                                                                                                                                         |
| `region`          | No       | Control plane region from `quota.regions`. Does NOT restrict where worker nodes are provisioned.                                                                                                                   |
| `version_channel` | No       | Kubernetes version, from `quota.versions` (use the `id` field). Pro/Enterprise only.                                                                                                                               |
| `release_channel` | No       | `rapid` (default), `stable` (Pro+), or `extended` (Enterprise). Controls upgrade pace.                                                                                                                             |
| `features`        | No       | `cfob_workload_logs_enabled`, `cfob_audit_logs_enabled`, `cfob_workload_metrics_label_required`: every tier. `gpu_sharing_strategy` (`none`/`mps`/`time_slicing`) + `gpu_max_shared_clients_per_gpu` (2-48): Pro+. |
| `networking`      | No       | `pod_cidr`, `service_cidr`, `dual_stack`, `pod_cidr_v6`, `service_cidr_v6`. Pro+, immutable after create.                                                                                                          |

### Other Cluster Commands

```bash
cloudfleet clusters list                    # List all clusters
cloudfleet clusters describe <cluster-id>   # Get cluster details
cloudfleet clusters update <cluster-id>     # Update cluster
cloudfleet clusters delete <cluster-id>     # Delete cluster
```

## Full-Replace Updates

`clusters update` and `fleets update` replace the entire resource: any field absent from the request is reset to its default. A flags-only update is rejected client-side before any network call. Read the current state, edit it, and pipe it back:

```bash
cloudfleet clusters describe <cluster-id> -o yaml \
  | cloudfleet clusters update <cluster-id> -f - --tier pro
```

Send the whole `describe` output. Updates ignore the fields set by Cloudfleet, such as `status`, `endpoint` and timestamps. A cluster's `region` and `networking` and a fleet's `id` are fixed at creation: leave them as they are, because an update with a different value fails. Do not select fields with `-q`, because every editable field left out is reset.

The same recipe edits one field on an existing fleet. Changing `scalingProfile` means sending the whole fleet back, providers included, because a body with only that field is rejected for having no enabled cloud provider:

```bash
cloudfleet clusters fleets describe <cluster-id> <fleet-id> -o yaml \
  | cloudfleet clusters fleets update <cluster-id> <fleet-id> -f - --scalingprofile conservative
```

**The Hetzner or UpCloud token survives this.** `describe` never returns the real key: it comes back as a row of asterisks, and sending that placeholder back means "keep the key I already have". Round-tripping it is safe and is the intended way to edit a fleet without re-supplying the secret. Do not try to substitute the real token, and do not warn the user that their credentials are at risk.

## Fleet Creation

A fleet connects one or more cloud provider accounts to enable auto-provisioned nodes.

### Hetzner

```bash
cloudfleet clusters fleets create <cluster-id> -f - <<EOF
{
  "id": "hetzner-fleet",
  "hetzner": {
    "enabled": true,
    "apiKey": "<hetzner-cloud-api-token>"
  },
  "limits": { "cpu": 24 }
}
EOF
```

Generate API token with "Read & Write" permissions in Hetzner Cloud Console → Security → API Tokens.

### AWS

```bash
cloudfleet clusters fleets create <cluster-id> -f - <<EOF
{
  "id": "aws-fleet",
  "aws": {
    "enabled": true,
    "controllerRoleArn": "arn:aws:iam::123456789012:role/cloudfleet-controller-role"
  },
  "limits": { "cpu": 48 }
}
EOF
```

AWS uses IAM Workload Identity Federation (credential-less access). You need to:

1. Create an IAM role with the required trust policy and permissions
2. Cloudfleet provides a Terraform module to automate IAM and VPC setup
3. Pass the resulting role ARN as `controllerRoleArn`

### GCP

```bash
cloudfleet clusters fleets create <cluster-id> -f - <<EOF
{
  "id": "gcp-fleet",
  "gcp": {
    "enabled": true,
    "project": "my-gcp-project-id"
  },
  "limits": { "cpu": 48 }
}
EOF
```

Requires:

- Grant IAM roles to Cloudfleet-managed service account
- Default VPC with automatic subnet creation in the GCP project

### UpCloud

```bash
cloudfleet clusters fleets create <cluster-id> -f - <<EOF
{
  "id": "upcloud-fleet",
  "upcloud": {
    "enabled": true,
    "apiKey": "<upcloud-api-token>"
  },
  "limits": { "cpu": 24 }
}
EOF
```

Create the token in the UpCloud Control Panel under Account → API tokens. It starts with `ucat_`. Leave **Allowed IP ranges** at the default. UpCloud tokens expire after at most 365 days, so replace the token in the fleet before then.

### Multi-Provider Fleet

A single fleet can include multiple providers:

```bash
cloudfleet clusters fleets create <cluster-id> -f - <<EOF
{
  "id": "multi-cloud",
  "hetzner": { "enabled": true, "apiKey": "<token>" },
  "aws": { "enabled": true, "controllerRoleArn": "arn:aws:iam::123456789012:role/cf-role" },
  "limits": { "cpu": 100 }
}
EOF
```

### Fleet Fields

| Field            | Description                                                                                                                                                                                                                        |
| ---------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`             | Fleet ID, set at creation                                                                                                                                                                                                          |
| `<provider>`     | `hetzner`, `aws`, `gcp`, or `upcloud`. Each needs `"enabled": true` plus its credentials. At least one must be enabled.                                                                                                            |
| `limits.cpu`     | Maximum total vCPU across all nodes in the fleet. Prevents runaway costs.                                                                                                                                                          |
| `scalingProfile` | `conservative` (the default), `balanced` or `aggressive`. Controls how eagerly the auto-provisioner consolidates under-utilized nodes: `balanced` repacks them only when the saving justifies the evictions.                       |
| `constraints`    | Map of label to allowed values, pinning what the auto-provisioner may pick. Each listed label needs >=1 value. Omitting the block applies server defaults, including `kubernetes.io/arch: ["amd64"]`, so arm64 must be opted into. |

Constraints keep placement rules out of every pod spec:

```json
"constraints": {
  "kubernetes.io/arch": ["amd64", "arm64"],
  "karpenter.sh/capacity-type": ["on-demand", "spot"],
  "cfke.io/instance-family": ["t3", "m5"]
}
```

### Other Fleet Commands

```bash
cloudfleet clusters fleets list <cluster-id>        # List fleets
cloudfleet clusters fleets describe <cluster-id> <fleet-id>  # Fleet details
cloudfleet clusters fleets update <cluster-id> <fleet-id>    # Update fleet
cloudfleet clusters fleets delete <cluster-id> <fleet-id>    # Delete fleet
```

## Self-Managed Nodes

### Requirements

- Ubuntu 22.04 or 24.04
- SSH access with root privileges
- Internet egress (TCP to _:443, UDP from :41641 to _._, UDP to _:3478)
- Can operate behind NAT without public IP

### CLI Command

```bash
cloudfleet clusters add-self-managed-node <cluster-id> \
  --host <ip-address> \
  --ssh-username root \
  --ssh-key ~/.ssh/id_rsa \
  --ssh-port 22 \
  --region datacenter-1 \
  --zone rack-a
```

| Flag                       | Default   | Description                 |
| -------------------------- | --------- | --------------------------- |
| `--host`                   | Required  | SSH host IP                 |
| `--ssh-username`           | `root`    | SSH user                    |
| `--ssh-key`                | SSH agent | Path to private key         |
| `--ssh-port`               | `22`      | SSH port                    |
| `--region`                 | Required  | Region label for scheduling |
| `--zone`                   | Required  | Zone label for scheduling   |
| `--install-nvidia-drivers` | false     | Install NVIDIA GPU drivers  |

The `--region` and `--zone` values become Kubernetes node labels (`topology.kubernetes.io/region` and `topology.kubernetes.io/zone`) for workload scheduling.

### Terraform

`cloudfleet_cfke_self_managed_node` (SSH into an existing machine) and `cloudfleet_cfke_node_join_information` (cloud-init for a new VM) are documented in the `terraform` skill.

### GPU Nodes

Add `--install-nvidia-drivers` to install NVIDIA drivers from Ubuntu's repository and configure the NVIDIA container runtime. Add GPU labels for scheduling:

```
"cfke.io/accelerator-name" = "V100"
```

### Node Removal

On the target machine:

```bash
sudo apt remove -y kubelet
sudo rm -rf /etc/kubernetes/ /var/lib/kubelet/
```

From the cluster:

```bash
kubectl delete node <node-name>
```
