# Penchalaiah Jammula

## Skillset

| Area | Skills |
|---|---|
| **CI/CD** | Jenkins, GitLab CI/CD, GitHub Actions, Azure DevOps, unit/SIL/PIL/HIL test stages, JFrog Artifactory |
| **Scripting** | Python, Bash/Shell, Perl, PowerShell, Batch, YAML, Groovy, CAPL |
| **DevOps & Platform** | Docker, Kubernetes, Helm, Terraform, Bicep, Ansible, ArgoCD, AWS, Azure |
| **Software Integration** | End-to-end integration on multicore ECUs, integration planning, delivery coordination, AUTOSAR BSW integration, ECU bring-up, integration testing (ASPICE SWE.5), first error analysis |
| **Embedded** | C/C++, Infineon AURIX, ST SPC58, TI Jacinto (ARM), AUTOSAR (EB tresos, DaVinci), CAN/CAN FD, XCP, Lauterbach TRACE32, CANoe |
| **Embedded Linux** | Yocto/BitBake, kas, linux-yocto kernel configuration, systemd |
| **Build Systems** | CMake, Bazel, Make, ccache, cross-compilation (GHS, TASKING, GCC) |
| **DevSecOps** | SBOM (SPDX, CycloneDX), cosign signing, Trivy/Grype, SAST, gitleaks, OIDC |
| **Quality & Safety** | ISO 26262, Automotive SPICE, ISO/SAE 21434, Polyspace, MISRA, IBM DOORS |

## Focus Areas

- Software Integration
- Build & Release Engineering
- DevOps & DevSecOps

## Pinned Projects

| Project | Description | Stack |
|---|---|---|
| [secure-linux-platform](https://github.com/penchalj/secure-linux-platform) | Hardened Yocto 6.0 LTS embedded Linux platform with a GitLab DevSecOps pipeline, shared and signed build cache, SBOM and runtime tests | Yocto, kas, GitLab CI, SBOM |
| [swarmforge-bazel-build](https://github.com/penchalj/swarmforge-bazel-build) | Reproducible Bazel build and release platform with caching, affected-test selection, SBOM, CVE gate and keyless signing | Bazel, GitHub Actions, Docker, cosign |
| [multi-stack-devops-infra-automation](https://github.com/penchalj/multi-stack-devops-infra-automation) | Multi-tier AWS infrastructure provisioned with Terraform and configured with Ansible | Terraform, Ansible, Docker, AWS |
| [kubernetes-voting-app-cicd](https://github.com/penchalj/kubernetes-voting-app-cicd) | GitOps deployment of polyglot microservices on Amazon EKS | GitHub Actions, ArgoCD, Kustomize, EKS |
