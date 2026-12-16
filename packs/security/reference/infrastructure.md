---
surface: devops
tier: prompt
languages: all
---

- [block-public-bucket-access] Enable every public-access-block setting on a new object storage bucket and serve reads through a CDN origin identity or signed URLs unless the bucket is a public website by design.
  prefer: block_public_acls = true, block_public_policy = true, restrict_public_buckets = true
  avoid: acl = "public-read"
- [restrict-open-ingress] Limit ingress from `0.0.0.0/0` and `::/0` to ports 80 and 443 on a public load balancer, and give SSH, RDP, database, cache and admin ports a named source range or security group.
  prefer: ingress { from_port = 5432, to_port = 5432, security_groups = [aws_security_group.app.id] }
  avoid: ingress { from_port = 0, to_port = 65535, cidr_blocks = ["0.0.0.0/0"] }
- [list-iam-actions-and-resources] List the specific actions and resources a statement needs in an IAM policy instead of `"Action": "*"`, a service wildcard such as `s3:*`, or `"Resource": "*"`.
  prefer: "Action": ["s3:GetObject"], "Resource": "arn:aws:s3:::reports-bucket/exports/*"
  avoid: "Action": "s3:*", "Resource": "*"
- [keep-secrets-out-of-iac-state] Pass secrets to IaC resources as secret-store references, ephemeral values or write-only arguments instead of values that persist in plan or state files, which `sensitive = true` does not prevent.
- [mount-build-secrets] Pass a build-time credential to a Dockerfile step with `RUN --mount=type=secret` instead of `ARG`, `ENV`, or a `COPY` that a later step deletes.
  prefer: RUN --mount=type=secret,id=npm_token,env=NPM_TOKEN npm ci
  avoid: ARG NPM_TOKEN followed by RUN npm ci
- [reference-container-secrets] Supply a credential to a container from a secret reference or a mounted secret file instead of a literal value in a manifest, a Compose `environment` entry or a Dockerfile `ENV`.
  prefer: valueFrom: { secretKeyRef: { name: db, key: password } }
  avoid: value: "<literal password>"
- [run-as-numeric-non-root] Set a numeric non-root `USER` in the final Dockerfile stage and `runAsNonRoot: true` in the pod security context.
  prefer: USER 10001:10001
  avoid: a final stage with no USER instruction
- [drop-container-privileges] Set `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `readOnlyRootFilesystem: true` and the `RuntimeDefault` seccomp profile on each container unless the workload needs a named exception.
- [avoid-host-access] Grant a container the one capability, device or volume it needs instead of `privileged: true`, `hostNetwork`, `hostPID`, a `hostPath` volume or a mounted container-runtime socket.
- [scope-kubernetes-rbac] Bind a namespaced `Role` listing specific resources and verbs instead of a `ClusterRoleBinding`, a `*` verb or resource, or `cluster-admin` when a workload needs Kubernetes API access.
- [disable-service-account-token-automount] Set `automountServiceAccountToken: false` on a pod that does not call the Kubernetes API.
- [require-imdsv2] Set `http_tokens = "required"` in the `metadata_options` of each EC2 instance and launch template.
  prefer: metadata_options { http_tokens = "required", http_put_response_hop_limit = 1 }
  avoid: an aws_instance with no metadata_options block
