<h1 align="center">Hi there, I'm Mohammed Armaan Kazi 👋</h1>

<h3 align="center">Cloud Infrastructure, DevOps & DevSecOps | AWS • Terraform • Kubernetes • Argo CD</h3>

<p align="center">
  Final-year B.Sc. IT student (May 2027), former DevOps Trainee Intern at KONCPT AI, and upstream CNCF contributor. I build and secure cloud infrastructure using Terraform, Kubernetes, Argo CD GitOps, Ansible, and shift-left GitHub Actions CI/CD gates.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mohammed-armaan-kazi">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://dev.to/mohammed_armaan_51c01b74e">
    <img src="https://img.shields.io/badge/DEV.to-0A0A0A?style=for-the-badge&logo=dev.to&logoColor=white" alt="DEV.to" />
  </a>
  <a href="mailto:mohammedarmaan936@gmail.com">
    <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>

---

### 🚀 Featured Cloud Infrastructure & Security Projects

A three-repository cloud and DevSecOps portfolio covering AWS EKS GitOps delivery, hardened container CI/CD, and automated Linux CIS hardening.

| 🏗️ CloudPulse Infrastructure (EKS & GitOps) | 🔒 CloudPulse Service (Container & DevSecOps) | 🛡️ Linux Host Security (CIS Hardening) |
| :--- | :--- | :--- |
| **[cloudpulse-eks-gitops-infra](https://github.com/mohammedarmaan936-sketch/cloudpulse-eks-gitops-infra)** | **[cloudpulse-devsecops-service](https://github.com/mohammedarmaan936-sketch/cloudpulse-devsecops-service)** | **[ansible-linux-cis-hardening](https://github.com/mohammedarmaan936-sketch/ansible-linux-cis-hardening)** |
| • **Terraform:** Multi-AZ AWS VPC (single NAT), EKS & least-privilege IAM<br>• **FinOps Gate:** Automated $250/mo PR cost guard (model estimates 38.1% lower monthly spend under single-NAT & Spot assumptions)<br>• **Argo CD:** Continuous GitOps reconciliation (`selfHeal`, `prune`)<br>• **Observability & Checks:** HPA, Prometheus, Grafana, Trivy & Kubeconform | • **FastAPI:** Telemetry & chaos microservice (`/simulate-surge`, `/simulate-outage`)<br>• **Hardened Runtime:** Multi-stage Docker build, non-root (`UID 10001`), read-only rootfs in Kubernetes<br>• **3-Stage CI/CD:** Ruff, Pytest, full-history Gitleaks & GHCR publishing<br>• **Trivy CVE Gate:** Resolved 3 HIGH-severity Starlette CVEs for a clean image scan | • **Ansible:** Modular, idempotent role for Ubuntu 22.04 / 24.04 LTS hosts<br>• **CIS Level 1:** Enforces 18 controls (SSH key-only auth, kernel sysctl, UFW, `/etc/shadow` permissions)<br>• **Compliance Scanner:** Zero-dependency Python scanner auditing 15 controls<br>• **CI Verification:** 4-gate GitHub Actions pipeline with Ubuntu Docker dry-run testing |

---

### 🌐 Upstream Open-Source Contributions (CNCF)

I contribute fixes to Kubernetes CRDs, manifests, and operator documentation across upstream CNCF repositories:

- ![Merged](https://img.shields.io/badge/MERGED-8957e5?style=flat-square&logo=github&logoColor=white) **[Argo CD (`argoproj/argo-cd#30792`)](https://github.com/argoproj/argo-cd/pull/30792):** Fixed invalid YAML parsing syntax in ApplicationSet Plugin Generator manifests by resolving unescaped double quotes inside Go template strings.
- ![Merged](https://img.shields.io/badge/MERGED-8957e5?style=flat-square&logo=github&logoColor=white) **[Prometheus Operator (`prometheus-operator/prometheus-operator#8950`)](https://github.com/prometheus-operator/prometheus-operator/pull/8950):** Corrected `PodMonitor` CRD schema (`endpoints` → `podMetricsEndpoints`) in exporter guides and updated `--secret-label-selector` / `--secret-field-selector` API list-watch troubleshooting documentation.

---

### ✍️ Technical Writing & Publications

- 📄 **[How I Cut AWS EKS Infrastructure Costs by 38.1% with Terraform, Spot Nodes, and an Automated Python FinOps Gate (Plus Argo CD GitOps)](https://builder.aws.com/content/3LtoKaWNWXYLGeCJSoIJoGIM2gf/how-i-cut-aws-eks-infrastructure-costs-by-381percent-with-terraform-spot-nodes-and-an-automated-python-finops-gate-plus-argo-cd-gitops)** — *Published on AWS Builder Center & [DEV.to](https://dev.to/mohammed_armaan_51c01b74e/how-i-cut-aws-eks-infrastructure-costs-by-381-with-terraform-spot-nodes-and-an-automated-python-jbo)*
- 📄 **[Automating CIS Level 1 Security Hardening & Drift Compliance Across AWS EC2 Ubuntu Fleets with Ansible and GitHub Actions](https://builder.aws.com/content/3M543NThOAJPThMorvMBi43ekOH/automating-cis-level-1-security-hardening-and-drift-compliance-across-aws-ec2-ubuntu-fleets-with-ansible-and-github-actions)** — *Published on AWS Builder Center & [DEV.to](https://dev.to/mohammed_armaan_51c01b74e/automating-cis-level-1-security-hardening-drift-compliance-across-aws-ec2-ubuntu-fleets-4ce)*
- 📄 **[How I Built a Shift-Left DevSecOps Pipeline for FastAPI & Kubernetes (And Caught 3 Real High-Severity CVEs with Trivy)](https://dev.to/mohammed_armaan_51c01b74e/how-i-built-a-shift-left-devsecops-pipeline-for-fastapi-kubernetes-and-caught-3-real-g8k)** — *Published on DEV.to, Medium & FAUN.dev*

---

### 🛠️ Core Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=aws,kubernetes,terraform,ansible,docker,githubactions,linux,prometheus,grafana,python,bash,git" alt="Tech Stack" />
</p>
