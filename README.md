# 🚀 60-Day Hands-On Azure Bicep + GitHub Actions Plan

This is a **fully hands-on, project-driven learning plan** combining:

* **Azure Cloud + Bicep (Infrastructure as Code)**
* **GitHub Actions (CI/CD & automation)**

By the end, you will have:

* A **production-style Azure infrastructure**
* **End-to-end CI/CD pipelines**
* A **strong GitHub portfolio** you can confidently explain in interviews

> ⏱️ Time: **1–2 hours/day**
> 🎯 Focus: *Build, deploy, break, fix, repeat*

---

## 🟢 Phase 1: Foundations (Days 1–14)

### **Day 1 – Environment Setup**

* Install Azure CLI, Bicep, Git
* Create GitHub repo
* Login to Azure

🛠 Hands-on:

* Create empty repo with `/bicep` and `.github/workflows`

---

### **Day 2 – First Bicep Deployment**

* Write Bicep for Storage Account
* Deploy via CLI

🛠 Hands-on:

* `az deployment group create`

---

### **Day 3 – GitHub Actions: Hello World**

* Create first workflow
* Trigger on push

🛠 Hands-on:

* Print repo name and branch

---

### **Day 4 – Parameters & Secrets**

* Bicep parameters
* GitHub Secrets

🛠 Hands-on:

* Pass location & env via parameters

---

### **Day 5 – Validation & What-If**

* `az bicep build`
* `what-if` deployment

🛠 Hands-on:

* Add validation step in GitHub Actions

---

### **Day 6 – Resource Groups & Tags**

* Naming conventions
* Tagging strategy

🛠 Hands-on:

* Enforce tags in Bicep

---

### **Day 7 – Review + Cleanup**

* Refactor templates
* Delete resources

🎯 Milestone: Comfortable with basic Bicep + Actions

---

## 🟡 Phase 2: Core Infrastructure + CI (Days 15–30)

### **Day 8 – Virtual Network**

* VNet & subnets

🛠 Hands-on:

* Deploy VNet using Bicep module

---

### **Day 9 – NSG & Security Rules**

* NSG creation
* Rule priorities

---

### **Day 10 – App Service Plan**

* Linux App Service Plan

---

### **Day 11 – Web App (.NET)**

* Deploy Web App
* Runtime configuration

---

### **Day 12 – CI Build Pipeline**

* Build .NET app in GitHub Actions

🛠 Hands-on:

* Build + test workflow

---

### **Day 13 – App Configuration**

* App settings
* Secure parameters

---

### **Day 14 – Mini Project 1**

* Infra + CI pipeline

🎯 Milestone: App builds automatically

---

### **Day 15 – Key Vault**

* Create Key Vault
* Store secrets

---

### **Day 16 – Managed Identity**

* Enable system-assigned identity

---

### **Day 17 – RBAC via Bicep**

* Role assignments

---

### **Day 18 – GitHub OIDC**

* Azure login without secrets

🛠 Hands-on:

* Replace service principal secrets

---

### **Day 19 – Infra Deployment via GitHub Actions**

* Deploy Bicep from pipeline

---

### **Day 20 – Deployment Slots**

* Staging slot

---

### **Day 21 – Monitoring**

* Log Analytics
* App Insights

---

### **Day 22 – Autoscaling**

* CPU-based autoscale

---

### **Day 23 – CI + CD Pipeline**

* Build → Deploy to staging

---

### **Day 24 – Manual Approval**

* GitHub Environments

---

### **Day 25 – Deploy to Production**

* Slot swap

---

### **Day 26 – Review & Refactor**

* Improve pipeline
* Reduce permissions

🎯 Milestone: Secure CI/CD working

---

## 🔴 Phase 3: Production Patterns (Days 31–60)

### **Day 27 – Bicep Modules**

* Network module
* App module

---

### **Day 28 – Multi-Environment Setup**

* dev / test / prod

---

### **Day 29 – Reusable Workflows**

* `workflow_call`

---

### **Day 30 – Composite Actions**

* Custom deploy action

---

### **Day 31 – Azure Policy**

* Tag enforcement

---

### **Day 32 – Cost Controls**

* Budgets
* SKU differences

---

### **Day 33 – Scheduled Pipelines**

* Nightly validation

---

### **Day 34 – Failure Notifications**

* Alerts on failure

---

### **Day 35 – Monorepo Strategy**

* Path filters

---

### **Day 36–45 – Final Project Build**

* Full infra
* CI/CD
* Security
* Monitoring

🛠 Hands-on:

* Iterate daily, commit improvements

---

### **Day 46–55 – Hardening & Optimization**

* Least privilege
* Faster pipelines

