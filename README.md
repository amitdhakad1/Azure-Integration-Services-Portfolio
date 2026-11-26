# 🚀 Azure Integration Services (AIS) — Enterprise Portfolio

Welcome to my **Azure Integration Services (AIS) & Cloud Automation** portfolio. This repository showcases 6 production-grade, real-world enterprise integration architectures covering **FinTech (UPI/NPCI)**, **Government Tax Compliance (GST E-Invoicing)**, **B2B EDI**, **Hybrid Connectivity**, **Infrastructure as Code (Terraform)**, and **Automated L2 Operations**.

---

## 📋 Overview of Projects

| # | Project Name | Core Azure Services | Key Integration Pattern |
| :--- | :--- | :--- | :--- |
| **01** | [UPI Payment & Reconciliation Gateway (NPCI Model)](#-1-upi-payment--reconciliation-gateway-npci-model) | APIM, Logic Apps (Standard), Service Bus, Azure SQL | Asynchronous Load-Leveling & Idempotency |
| **02** | [Automated GST / E-Invoicing Compliance Engine](#-2-automated-gst--e-invoicing-compliance-engine) | Logic Apps, Integration Account (Liquid), Key Vault, Blob | B2G Schema Transformation & Digital Signing |
| **03** | [B2B Supplier Order Processing (EDI X12 to JSON)](#-3-b2b-supplier-order-processing-edi-x12-to-json) | Logic Apps, Integration Account (X12), SFTP, SQL | Legacy EDI Debatching & 997 ACK Generation |
| **04** | [Hybrid On-Premises SQL Data Sync](#-4-hybrid-on-premises-sql-data-sync) | Logic Apps, On-Premises Data Gateway (OPDG), SQL Server | Zero-Port-Exposure Hybrid Connectivity |
| **05** | [Modular AIS Infrastructure Provisioning (IaC)](#-5-modular-ais-infrastructure-provisioning-iac) | Terraform, Azure VNET, Private Endpoints, Managed Identity | Infrastructure as Code & Zero-Trust Networking |
| **06** | [Self-Healing Daily Health Check (DHC) Monitor](#-6-self-healing-daily-health-check-dhc-monitor) | Python SDK, Azure Monitor, App Insights, Service Bus DLQ | Automated L2 Observability & Auto-Recovery |

---

## 🏗️ Detailed Architecture Flows

### 1. UPI Payment & Reconciliation Gateway (NPCI Model)
* **Business Use Case:** Handles high-volume merchant UPI payment requests and asynchronous NPCI switch callbacks with zero message loss and strict duplicate prevention.
* **Architecture Flow:**
```text
[Merchant App / Postman]
       │  (1. POST /api/v1/upi/pay - JSON Payload)
       ▼
[Azure API Management (APIM)] ──► (JWT Validation, IP Rate Limiting, JSON Schema Check)
       │  (2. Enqueue Message - HTTP 202 Accepted)
       ▼
[Azure Service Bus Queue] ──────► (Duplicate Detection Window: 10m + Dead-Lettering)
       │  (3. Peek-Lock Trigger)
       ▼
[Azure Logic App (Standard)]
       ├──► (4. Check Idempotency in Azure SQL)
       ├──► (5. Invoke Mock NPCI Switch API via APIM)
       └──► (6. Update Merchant Ledger & Send Callback)
```

---

### 2. Automated GST / E-Invoicing Compliance Engine
* **Business Use Case:** Automates B2G (Business-to-Government) tax filing by converting raw ERP invoices into Indian Government NIC IRP standard JSON schemas and retrieving IRNs (Invoice Reference Numbers).
* **Architecture Flow:**
```text
[ERP System (SAP / Oracle)]
       │  (1. Upload Raw Invoice Batch)
       ▼
[Azure Blob Storage / SFTP] ────► (2. Event Trigger)
       │
       ▼
[Azure Logic App + Integration Account]
       ├──► (3. Liquid Map: Transform ERP JSON ➔ Govt IRP Schema + Auto IGST/CGST Calc)
       ├──► (4. Azure Key Vault: Fetch Auth Tokens & Signing Certificates)
       └──► (5. POST to Mock Govt E-Invoice API via APIM)
              │
              ▼
       [Parse IRN & Signed QR] ──► (6. Archive Compliant Invoice & Alert Finance Team)
```

---

### 3. B2B Supplier Order Processing (EDI X12 to JSON)
* **Business Use Case:** Modernizes legacy vendor supply chains by parsing traditional ANSI X12 (EDI 850 Purchase Orders) into modern REST/JSON payloads.
* **Architecture Flow:**
```text
[External Vendor SFTP]
       │  (1. Drop EDI X12 850 Batch File)
       ▼
[Azure Logic App]
       ├──► (2. X12 Decode & Debatch via Integration Account)
       ├──► (3. Generate & Send 997 Functional Acknowledgment)
       ├──► (4. Transform XML to Modern JSON via Liquid Template)
       └──► (5. Insert Order into Warehouse ERP API / Azure SQL)
```

---

### 4. Hybrid On-Premises SQL Data Sync
* **Business Use Case:** Securely synchronizes cloud e-commerce orders with an on-premises legacy SQL Server database without exposing inbound firewall ports.
* **Architecture Flow:**
```text
[Cloud Order Service]
       │  (1. Publish Order Event)
       ▼
[Azure Event Grid / Service Bus]
       │  (2. Trigger Workflow)
       ▼
[Azure Logic App]
       │  (3. Encrypted Outbound Tunnel)
       ▼
[On-Premises Data Gateway (OPDG)]
       │  (4. Execute Parameterized Stored Procedure)
       ▼
[Local On-Premises SQL Server]
```

---

### 5. Modular AIS Infrastructure Provisioning (IaC)
* **Business Use Case:** Eliminates manual portal deployment errors by provisioning isolated, VNET-integrated integration environments (Dev/QA/Prod) in under 20 minutes.
* **Architecture Flow:**
```text
[GitHub / Azure DevOps CI/CD]
       │  (1. terraform plan & apply)
       ▼
[Modular Terraform Blueprint]
       ├──► [Azure VNET & Subnets + Private Endpoints]
       ├──► [Azure Logic App (Standard - WS1) + System Managed Identity]
       ├──► [Azure Service Bus (Standard) + Queues/Topics]
       └──► [Azure Key Vault & Storage Account]
```

---

### 6. Self-Healing Daily Health Check (DHC) Monitor
* **Business Use Case:** Automates L2 production support health checks by scanning Service Bus Dead-Letter Queues (DLQ) and failed Logic App runs every morning.
* **Architecture Flow:**
```text
[Scheduled Cron / Azure Automation]
       │  (1. Trigger Python Monitoring Script)
       ▼
[Azure Monitor & Service Bus Management SDK]
       ├──► (2. Authenticate via DefaultAzureCredential / Managed Identity)
       ├──► (3. Scan Active vs. Dead-Letter Message Counts)
       └──► (4. Threshold Breached? ➔ Trigger Logic App Webhook ➔ Teams/Email Alert)
```

---

## 🛠️ Tech Stack & Tools
* **Integration:** Azure Logic Apps (Standard & Consumption), Azure API Management (APIM), Azure Service Bus, Azure Event Grid, Azure Functions, Integration Account.
* **Data & Mapping:** Liquid Templates, XSLT, JSON Schema, XML/X12, Azure SQL, Blob Storage.
* **Security & DevOps:** Terraform, Bicep, OAuth 2.0 / JWT, Managed Identity, Azure Key Vault, DigiCert SSL/TLS, VNET Integration, Python, Bash.
