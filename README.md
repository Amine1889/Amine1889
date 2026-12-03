# Hi, I'm Amine BETTAIEB 👋

**Final-year cybersecurity engineering student at [ESPRIT](https://esprit.tn) (Tunisia)**: Network Infrastructure & Data Security.
I like detection engineering: turning noisy security alerts into decisions an analyst can trust.

🎯 Looking for a **6-month end-of-studies internship (PFE) from January 2027**: SOC, detection engineering, security automation.

---

## 🔭 Projects

### 🛡️ SOC Sentinel · *Internship project, Attijari Bank (Jul–Aug 2026)*
Alert-triage console built on top of the **Wazuh** SIEM.
- Severity score from 0 to 100 for every alert, based on 6 weighted factors
- Correlation rules that group related alerts into incidents mapped to **MITRE ATT&CK**
- **ML false-positive filter** ([code & results](https://github.com/Amine1889/soc-sentinel-fp-model)): logistic regression trained on the public *Windows-APT 2025* dataset (102k lab alerts). I found and removed features that leaked the label (a leaky model scored 99.5 %), then validated the clean one on a holdout, with 5-fold CV and on later days it never saw: ~95–96 % accuracy, ROC-AUC 0.99
- Exported to JSON and scored in Java, matching scikit-learn exactly (verified on 3,000 alerts)
- Analyst stays in the loop: escalation to **TheHive** is a manual decision
- Stack: `Java 21` · `JavaFX` · `SQLite` · `Python / scikit-learn` · `Wazuh` · `TheHive`
- Validated in a lab environment

### 🦅 [IntelHawks: banking threat intelligence platform](https://github.com/Amine1889/intelhawks-banking-cti) · *Team project at ESPRIT (6 people)*
Platform between the Wazuh SIEM and the analyst: alerts are enriched with threat intel and asset context, scored, explained and, above a threshold, pushed to a SOAR.
- Enrichment: **MISP**, IOC feeds, CVE/EPSS, MITRE ATT&CK · Scoring: **XGBoost + SHAP**, Random Forest, DBSCAN campaign clustering
- LLM triage notes, **Shuffle SOAR** webhook · `FastAPI` · `PostgreSQL` · `React` · `Docker`
- **My part**: configuration of the lab servers, and contribution to the development of the platform

### 🔐 [DevSecOps pipeline for OWASP Juice Shop](https://github.com/bichiouyahya/devsecops-project) · *Team project with [@bichiouyahya](https://github.com/bichiouyahya)*
One **GitHub Actions** pipeline with ordered stages and quality gates. My part: **build & runtime security**.
- **IaC & Dockerfile scanning**: Hadolint, Checkov; base images pinned by digest, healthcheck added
- **SCA & SBOM**: Trivy and npm audit, compared side by side; CycloneDX SBOM with Syft; fixed **critical crypto-js CVEs**
- **Image security**: Trivy image scan, push to GHCR, **Cosign** signing by digest and verification
- **DAST**: OWASP ZAP baseline scan against the signed image
- **SAST**: SonarQube Cloud with a PR quality gate
- **Deployment**: signed image deployed to an ephemeral **kind** staging cluster, blocked if the signature doesn't verify

### ⚙️ [devops_project](https://github.com/Amine1889/devops_project) · *CI/CD with Jenkins, Docker & Kubernetes*
Spring Boot REST API shipped through a full pipeline: Maven build & tests → **SonarQube** → Docker image → Docker Hub → **Kubernetes** (2 replicas).
- Secrets kept out of the repo (Jenkins credentials, Kubernetes Secrets), non-root container
- Stack: `Java 17` · `Spring Boot` · `Jenkins` · `SonarQube` · `Docker` · `Kubernetes`

---

## 🧰 Tech

- **Security**: Wazuh · Suricata · Zeek · TheHive · MISP · Cortex · Shuffle · MITRE ATT&CK · CIS Benchmarks
- **Languages**: Python · Java · Bash
- **Infra & DevOps**: Linux · Docker · Kubernetes · GitHub Actions · Jenkins · Git · Zabbix
- **AppSec / Supply chain**: Trivy · Checkov · Hadolint · Syft (SBOM) · Cosign · OWASP ZAP · SonarQube · Semgrep · Gitleaks
- **Data / ML**: scikit-learn · pandas · model evaluation (leakage checks, cross-validation)

## 📜 Certifications
Cisco **CyberOps Associate** · Cisco **NIDS4** · AWS Academy **Cloud Security Foundations** · Hedera **HCF** & **HCDA**

## 📫 Contact
[LinkedIn](https://www.linkedin.com/in/mohamed-amine-bettaieb-556149273/) · Mohamedamine.Bettaieb@esprit.tn

*🇹🇳 Arabic · 🇫🇷 French · 🇬🇧 English*
