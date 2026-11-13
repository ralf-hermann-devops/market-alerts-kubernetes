# ADR 005: Staged deployment from Docker to EKS

## Context

The application can be tested locally with Docker Compose and has Kubernetes manifests organized with Kustomize. Moving directly to a cloud cluster would introduce AWS infrastructure concerns before the application and Kubernetes configuration have been validated independently.

## Decision

Build and validate the application in stages: Docker Compose for local container testing, a self-managed local Kubernetes cluster for Kubernetes testing, and Amazon EKS when cloud deployment is needed. Keep shared application manifests as portable as practical and isolate environment-specific changes in Kustomize overlays.

Keep both Kubernetes operating models as supported deployment paths:

- **On-premises / local Kubernetes:** an operator provisions and manages the cluster, then uses the project bootstrap scripts to install prerequisites, configure secrets, and apply the application manifests.
- **AWS / Amazon EKS:** AWS infrastructure is provisioned with Terraform, and Argo CD is the planned GitOps control plane for installing and reconciling Kubernetes add-ons and application resources from Git.

This split is intentional. The project will showcase both a more self-managed, operator-driven approach and a more automated, managed-cloud approach as successive operational maturity levels. The AWS path is an evolution in how the cluster and its workloads are operated, not a replacement for or deprecation of the on-premises path.

## Rationale

- Docker Compose verifies image builds, configuration, and service communication without requiring Kubernetes.
- A local cluster verifies Kubernetes resources and their interactions without cloud costs or dependencies.
- Once both stages work, failures introduced in EKS can be investigated as cloud infrastructure or integration issues.
- Reusing shared manifests makes the move to EKS a controlled migration rather than a separate deployment design.
- Supporting both operating models makes the operational differences visible: on-premises keeps cluster setup and deployment under operator control, while EKS adds managed cloud infrastructure and GitOps reconciliation.
- Keeping the on-premises path preserves a useful self-managed deployment option and demonstrates that Kubernetes operations do not require a cloud provider.

## Trade-offs

- Local Kubernetes does not reproduce all EKS behavior, including AWS networking, IAM, and cloud storage integrations.
- Maintaining local and cloud configurations requires care to prevent overlays from drifting.
- The two paths intentionally have different setup and lifecycle responsibilities. Avoid duplicating shared application configuration or allowing the Python bootstrap and Argo CD to manage the same resources in one cluster.
- The staged approach adds validation steps, but helps isolate problems and avoids making everyday development depend on AWS.

## Implementation

- Use the existing Docker Compose setup for local image and service testing. Its development credentials are disposable and must not be used in shared or production environments.
- Use a local Kubernetes cluster such as kind or Minikube to validate manifests, services, configuration, storage, health checks, and resource settings.
- Keep the on-premises bootstrap flow operator-driven and self-contained, including its cluster-specific setup and secret handling.
- When moving to EKS, use Terraform for AWS infrastructure. Bootstrap Argo CD after the cluster exists, then use it to reconcile the EKS-specific Kubernetes configuration from Git.
- Keep genuinely common application resources in the Kustomize base and use environment-specific overlays for differences such as load balancing, storage, identity, and secret integration. Give each resource a single deployment owner in each cluster.
- Publish deployable images to a container registry such as Amazon ECR for EKS.

## Transition Criteria
- Start with local tests and Docker Compose
- Move from Docker Compose to a local Kubernetes cluster when images start reliably and the application works with its dependencies in containers.
- Move from local Kubernetes to EKS when the application and manifests work locally and are ready for testing AWS integrations. Reassess the shared base and overlays EKS-specific requirements divert from local Kubernetes configurations

## CI/CD
- Introduce CI early, while development is still local. Run the existing automated tests and Docker Compose image builds on pull requests so changes are checked consistently before merging.
- Extend and adapt the local testing tools as automated CI testing and deployment grow. Keep them usable for manual testing on users' local machines, as originally intended. Automation should build on these tools rather than replace them or change their original purpose.
- Add CD when EKS and its infrastructure, registry, and secret access are ready. Start with a gated or manually approved deployment. Automate promotion further once deployments are repeatable and rollback procedures are understood.
