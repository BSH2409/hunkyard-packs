---
surface: devops
tier: prompt
languages: all
---

- [block-public-bucket-access] Turn on all four public-access-block settings of a new object storage bucket and serve reads through a CDN or signed URLs, unless the bucket is public by design.
  prefer: block_public_acls, ignore_public_acls, block_public_policy and restrict_public_buckets = true
  avoid: acl = "public-read"
- [restrict-open-ingress] Open ingress from `0.0.0.0/0` only on the ports a public service needs, and give SSH, RDP, database, cache and admin ports a named source range or security group.
  prefer: ingress { from_port = 5432, to_port = 5432, security_groups = [aws_security_group.app.id] }
  avoid: ingress { from_port = 0, to_port = 65535, cidr_blocks = ["0.0.0.0/0"] }
- [list-iam-actions-and-resources] List the actions and resources an IAM statement needs instead of `"Action": "*"`, a service wildcard such as `s3:*`, or `"Resource": "*"`, unless the action supports only `*`.
  prefer: "Action": ["s3:GetObject"], "Resource": "arn:aws:s3:::reports-bucket/exports/*"
  avoid: "Action": "s3:*", "Resource": "*"
- [keep-secrets-out-of-iac-state] Pass secrets to IaC resources as secret-store references, ephemeral values or write-only arguments instead of values that persist in plan or state files, which `sensitive = true` does not prevent.
- [mount-build-secrets] Pass a build-time credential to a Dockerfile step with `RUN --mount=type=secret` instead of `ARG`, `ENV`, or a `COPY` that a later step deletes.
  prefer: RUN --mount=type=secret,id=npm_token,env=NPM_TOKEN npm ci
  avoid: ARG NPM_TOKEN followed by RUN npm ci
- [reference-container-secrets] Supply a credential to a container from a secret reference or a mounted secret file instead of a literal value in a manifest, a Compose `environment` entry or a Dockerfile `ENV`.
  prefer: valueFrom: { secretKeyRef: { name: db, key: password } }
  avoid: value: "<literal password>"
- [run-as-numeric-non-root] Set a numeric non-root `USER` in the final Dockerfile stage and `runAsNonRoot: true` in the pod security context, unless the image has to start as root.
  prefer: USER 10001:10001
  avoid: a final stage with no USER instruction
- [drop-container-privileges] Set `allowPrivilegeEscalation: false`, `capabilities.drop: ["ALL"]`, `readOnlyRootFilesystem: true` and the `RuntimeDefault` seccomp profile on each container unless the workload needs a named exception.
- [avoid-host-access] Grant a container the one capability, device or volume it needs instead of `privileged`, `hostNetwork`, `hostPID`, a `hostPath` volume or the runtime socket, unless it is a node agent.
- [scope-kubernetes-rbac] Give a workload Kubernetes API access through a `Role` that lists specific resources and verbs, using a `ClusterRole` only for cluster-scoped resources.
- [disable-service-account-token-automount] Set `automountServiceAccountToken: false` on a pod that does not call the Kubernetes API.
- [require-imdsv2] Set `http_tokens = "required"` in the `metadata_options` of each EC2 instance and launch template.
  prefer: metadata_options { http_tokens = "required" }
  avoid: metadata_options { http_tokens = "optional" }
