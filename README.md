<div align="center">

<img src="pictures/logo.png" width="750" alt="PhishIntel Platform Logo"/>

# 🛡️ PhishIntel — AI-Powered Phishing Investigation & Threat Attribution Platform

> **An enterprise-grade, automated phishing email analysis and threat intelligence correlation platform built for academic cybersecurity research and real-world SOC workflows.**

---

[![OS](https://img.shields.io/badge/OS-Linux-red?style=for-the-badge&logo=linux)](https://www.linux.org/)
[![Python](https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge&logo=python)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/Flask-2.0.1-lightgrey?style=for-the-badge&logo=flask)](https://flask.palletsprojects.com/)
[![Docker](https://img.shields.io/badge/Docker-Supported-2496ED?style=for-the-badge&logo=docker)](./docker/)
[![TheHive](https://img.shields.io/badge/TheHive-Integrated-orange?style=for-the-badge)](https://thehive-project.org/)
[![MISP](https://img.shields.io/badge/MISP-Integrated-red?style=for-the-badge)](https://www.misp-project.org/)
[![Cortex](https://img.shields.io/badge/Cortex-Integrated-blueviolet?style=for-the-badge)](https://github.com/TheHive-Project/Cortex)
[![License](https://img.shields.io/badge/License-AGPL%20v3-green?style=for-the-badge)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)]()
[![Academic](https://img.shields.io/badge/Project-Academic%20Research-informational?style=for-the-badge&logo=academia)]()

</div>

---

## 📌 Table of Contents

- [Overview](#-overview)
- [Key Features](#-key-features)
- [System Architecture](#-system-architecture)
- [Investigation Workflow](#-investigation-workflow)
- [Technologies Used](#-technologies-used)
- [Installation](#-installation)
  - [Option A — Docker (Recommended)](#option-a--docker-recommended)
  - [Option B — Manual Installation from Scratch](#option-b--manual-installation-from-scratch)
- [Configuration](#-configuration)
- [Usage Guide](#-usage-guide)
- [Investigation Pipeline](#-investigation-pipeline)
- [Example Investigation Scenario](#-example-investigation-scenario)
- [Analyzer Configuration](#-analyzer-configuration)
- [Whitelist Management](#-whitelist-management)
- [Platform Screenshots](#-platform-screenshots)
- [Project Structure](#-project-structure)
- [Future Enhancements](#-future-enhancements)
- [Learning Outcomes](#-learning-outcomes)
- [Disclaimer](#-disclaimer)

---

## 🔍 Overview

**PhishIntel** is a full-stack, automated phishing email investigation and threat attribution platform developed as a cybersecurity research project. It is designed to replicate and extend the capabilities of a real-world **Security Operations Center (SOC)** triage pipeline — enabling analysts to move from raw suspicious email to a final, evidence-backed verdict with minimal manual effort.

The platform integrates three industry-standard open-source security tools — **TheHive** (case management), **Cortex** (threat analysis engine), and **MISP** (Malware Information Sharing Platform) — into a unified, analyst-friendly web interface built with Python and Flask. The result is an end-to-end workflow that automates observable extraction, multi-engine threat correlation, IOC tagging, case lifecycle management, and automated user notification.

### How It Works (High-Level)

<img src="pictures/overview.png" width="700" alt="High-level system overview"/>

| Step | Actor | Action |
|------|-------|--------|
| 1 | Attacker | Launches a phishing campaign targeting end users |
| 2 | User | Forwards the suspicious email as an `.eml` attachment to the PhishIntel inbox |
| 3 | Analyst | Opens the PhishIntel dashboard, selects the email for investigation |
| 4 | Platform | Parses the email, extracts observables, creates a structured case in TheHive |
| 5 | Cortex | Runs 40+ analyzers across all extracted IOCs in parallel |
| 6 | Platform | Aggregates analyzer results and computes a final maliciousness verdict |
| 7 | Platform/Analyst | Closes the case, notifies the user, and exports to MISP if malicious |

---

## 🚀 Key Features

### 🔬 Core Investigation Capabilities
- **Automated Email Parsing** — Extracts headers, body text, embedded URLs, attached files, and hashes from raw `.eml` files with no manual intervention
- **Multi-Vector IOC Extraction** — Identifies and normalizes IP addresses, domains, URLs, email addresses, file names, MIME types, and cryptographic hashes
- **Parallel Threat Analysis** — Dispatches 40+ Cortex analyzers concurrently across every extracted observable for rapid triage
- **Intelligent Verdict Engine** — Computes a `malicious` / `suspicious` / `safe` verdict by aggregating weighted analyzer results using a configurable scoring model
- **IOC Flagging** — Automatically marks confirmed malicious observables as Indicators of Compromise (IOCs) within TheHive case

### 🗂️ Case Management & Workflow
- **Automated Case Lifecycle** — Creates, manages, and closes TheHive cases end-to-end, including structured task assignment and resolution tagging
- **Structured Task Pipeline** — Each investigation follows a defined three-task workflow: user notification → observable analysis → verdict delivery
- **Analyst Override** — When the verdict is `suspicious` (non-deterministic), the platform escalates to the analyst for manual review via TheHive's full case interface
- **Case Export to MISP** — Confirmed malicious cases are automatically exported to MISP as structured threat events for cross-campaign attribution

### 🌐 Threat Intelligence Correlation
- **MISP Integration** — Cross-references extracted IOCs against historical MISP events to detect repeat attacker infrastructure
- **Threat Attribution Support** — Correlates domains, IPs, and email headers across past incidents for attacker profiling
- **URL Unshortening** — Automatically expands shortened URLs before analysis to reveal true destination infrastructure
- **YARA Rule Scanning** — Applies custom YARA rules against email attachments for pattern-based malware detection

### 🖥️ Platform & UX
- **Real-Time Analysis Dashboard** — Streams analysis progress live to the analyst via WebSocket (Socket.IO), with no page reload required
- **Configurable Analyzer Levels** — Allows fine-tuned control over how each analyzer's output is interpreted via `analyzers_level_conf.json`
- **Dynamic Whitelist** — Prevents false positives by whitelisting known-safe IPs, domains, hashes, and patterns via regex or exact match
- **Automated User Notification** — Sends email alerts to users when analysis starts and when the verdict is ready via the Mailer responder
- **Docker-Ready Deployment** — Full containerized deployment with Docker Compose for fast, reproducible environment setup

---

## 🏗️ System Architecture

PhishIntel follows a **microservices-oriented architecture** where distinct security tools are loosely coupled through REST APIs and a Python orchestration layer.

```
┌──────────────────────────────────────────────────────────────────┐
│                        ANALYST INTERFACE                         │
│              Flask Web App (HTML + Bootstrap + JS)               │
│          Real-time updates via Socket.IO (WebSocket)             │
└─────────────────────────────┬────────────────────────────────────┘
                              │ AJAX / HTTP / WebSocket
┌─────────────────────────────▼────────────────────────────────────┐
│                    PHISHINTEL CORE (Python 3)                     │
│                                                                   │
│   ┌─────────────┐  ┌──────────────────┐  ┌────────────────────┐  │
│   │ list_emails │  │ case_from_email  │  │   run_analysis     │  │
│   │    .py      │  │      .py         │  │      .py           │  │
│   │             │  │                  │  │                    │  │
│   │ IMAP Fetch  │  │ Header Parsing   │  │ Analyzer Dispatch  │  │
│   │ Email List  │  │ IOC Extraction   │  │ Verdict Engine     │  │
│   │ Dedup Check │  │ Case Creation    │  │ IOC Flagging       │  │
│   └──────┬──────┘  └────────┬─────────┘  └────────┬───────────┘  │
└──────────┼──────────────────┼─────────────────────┼──────────────┘
           │                  │                      │
    ┌──────▼──────┐   ┌───────▼───────┐   ┌─────────▼──────────┐
    │  IMAP Mail  │   │   TheHive     │   │      Cortex         │
    │   Server    │   │  (Case Mgmt)  │   │  (Analysis Engine)  │
    │  (Gmail)    │   │  TheHive4py   │   │  Cortex4py          │
    └─────────────┘   └───────┬───────┘   └─────────┬──────────┘
                              │                      │
                      ┌───────▼───────┐   ┌─────────▼──────────┐
                      │     MISP      │   │   40+ Analyzers     │
                      │ (Threat Intel │   │  VirusTotal, Shodan │
                      │  Sharing)     │   │  OTX, PhishTank...  │
                      └───────────────┘   └────────────────────┘
```

### Core Python Modules

| Module | Responsibility |
|--------|---------------|
| `thephish_app.py` | Flask application entry point; routes and Socket.IO event handlers |
| `list_emails.py` | IMAP connection, email enumeration, deduplication, and metadata extraction |
| `case_from_email.py` | Email parsing, observable extraction, TheHive case and task creation |
| `run_analysis.py` | Cortex analyzer orchestration, result aggregation, verdict computation, MISP export |
| `ws_logger.py` | WebSocket-based real-time logging handler for the frontend dashboard |

---

## 🔄 Investigation Workflow

The following Mermaid diagram illustrates the complete end-to-end investigation pipeline:

```mermaid
flowchart TD
    A([👤 End User\nReceives Phishing Email]) -->|Forwards as .eml attachment| B[📬 PhishIntel Mailbox\nGmail / IMAP]
    B --> C{📋 Analyst Dashboard\nList Emails}
    C -->|Click Analyze| D[⚙️ Email Parsing Engine\ncase_from_email.py]

    D --> D1[Extract: URLs]
    D --> D2[Extract: IP Addresses]
    D --> D3[Extract: Domains]
    D --> D4[Extract: Email Addresses]
    D --> D5[Extract: Attachments & Hashes]

    D1 & D2 & D3 & D4 & D5 --> E[🗂️ TheHive\nCreate Case + Observables]

    E --> F[📧 Notify User\nAnalysis Started — Mailer Responder]
    E --> G[🔬 Cortex\nDispatch 40+ Analyzers in Parallel]

    G --> G1[VirusTotal]
    G --> G2[Shodan]
    G --> G3[PhishTank]
    G --> G4[OTX / AbuseIPDB]
    G --> G5[MISP Lookup]
    G --> G6[YARA / FileInfo]

    G1 & G2 & G3 & G4 & G5 & G6 --> H[📊 Verdict Engine\nrun_analysis.py]

    H -->|Malicious| I[🔴 VERDICT: MALICIOUS\nFlag IOCs in TheHive\nExport Case → MISP\nNotify User]
    H -->|Safe| J[🟢 VERDICT: SAFE\nClose Case\nNotify User]
    H -->|Suspicious| K[🟡 VERDICT: SUSPICIOUS\nEscalate to Analyst\nManual Review Required]

    K -->|Analyst Concludes| L[✅ Analyst Closes Case\nOptional MISP Export\nUser Notification]
    I & J & L --> M([🏁 Investigation Complete])
```

---

## 🧰 Technologies Used

### Backend
| Technology | Version | Purpose |
|------------|---------|---------|
| **Python** | 3.8+ | Core application language |
| **Flask** | 2.0.1 | Web framework and REST API server |
| **Flask-SocketIO** | 5.1.1 | Real-time bidirectional WebSocket communication |
| **eventlet** | 0.31.1 | Async WSGI server with WebSocket support |
| **TheHive4py** | 1.8.1 | Python client for TheHive REST API |
| **Cortex4py** | 2.1.0 | Python client for Cortex REST API |
| **ioc-finder** | 6.0.1 | IOC extraction from unstructured text |
| **python-magic** | 0.4.24 | MIME type detection for attachments |
| **BeautifulSoup4** | 4.9.3 | HTML body parsing |
| **dnspython** | 1.16.0 | DNS resolution utilities |

### Frontend
| Technology | Purpose |
|------------|---------|
| **Bootstrap 4** | Responsive UI framework |
| **Socket.IO (JS)** | Real-time analysis progress streaming |
| **Font Awesome** | Security-themed iconography |
| **jQuery / AJAX** | Asynchronous server communication |

### Infrastructure & Integrations
| Tool | Role |
|------|------|
| **TheHive** | Security incident case management platform |
| **Cortex** | Observable analysis and threat intelligence engine (40+ analyzers) |
| **MISP** | Threat intelligence sharing and IOC correlation |
| **Docker / Docker Compose** | Containerized deployment orchestration |
| **Gmail / IMAP** | Secure email ingestion channel |

---

## 📦 Installation

### Prerequisites

Before proceeding, ensure the following are available in your environment:

- Linux-based OS (Ubuntu 20.04 LTS recommended)
- Python 3.8+
- Docker & Docker Compose (for Option A)
- Running instances of TheHive, Cortex, and MISP
- A dedicated Gmail address (or any IMAP-compatible mailbox)

---

### Option A — Docker (Recommended)

The fastest way to get the full platform running. The provided Docker Compose template bootstraps TheHive, Cortex, MISP, and the PhishIntel application in a single command.

```bash
# 1. Navigate to the docker folder
cd docker/

# 2. Start all services
docker-compose up -d

# 3. Verify all containers are running
docker ps
```

> 📖 For detailed Docker-based configuration (TheHive API keys, Cortex analyzer setup, MISP sync user), refer to the **[Docker Setup Guide](docker/README.md)**.

---

### Option B — Manual Installation from Scratch

Use this method for full control over your deployment environment, or for integration with existing TheHive/Cortex/MISP infrastructure.

**Requirements:**
- An operational TheHive instance
- An operational Cortex instance
- An operational MISP instance
- A configured IMAP mailbox

#### Step 1 — Download the Project

```bash
git clone https://github.com/your-username/PhishIntel.git
cd PhishIntel/app
```

#### Step 2 — Create and Activate a Python Virtual Environment

```bash
sudo apt install python3-venv
python3 -m venv venv
source venv/bin/activate
```

#### Step 3 — Install Python Dependencies

```bash
pip install -r requirements.txt
```

#### Step 4 — Patch TheHive4py (Mailer Responder Support)

The Mailer responder requires a `run_responder()` function in TheHive4py. Apply the patch with the following command (adjust the Python version path if needed):

```bash
(cat << _EOF_


    def run_responder(self, responder_id, object_type, object_id):
        req = self.url + "/api/connector/cortex/action"
        try:
            data = json.dumps({ "responderId": responder_id, "objectType": object_type, "objectId": object_id})
            return requests.post(req, headers={"Content-Type": "application/json"}, data=data, proxies=self.proxies, auth=self.auth, verify=self.cert)
        except requests.exceptions.RequestException as e:
            raise TheHiveException("Responder run error: {}".format(e))
_EOF_
) | tee -a venv/lib/python3.8/site-packages/thehive4py/api.py > /dev/null
```

#### Step 5 — Configure the Application

Edit `configuration.json` with your environment's credentials and endpoints (see [Configuration](#-configuration) below).

#### Step 6 — Update Frontend URLs

In `templates/index.html`, replace the default `href` values in the sidebar navigation with the actual URLs of your TheHive, Cortex, and MISP instances:

```html
<li class="nav-item">
  <a class="nav-link" href="http://YOUR_THEHIVE_URL:9000" ...>
<li class="nav-item">
  <a class="nav-link" href="http://YOUR_CORTEX_URL:9001" ...>
<li class="nav-item">
  <a class="nav-link" href="https://YOUR_MISP_URL" ...>
```

#### Step 7 — Launch the Platform

```bash
python3 thephish_app.py
```

The platform will be accessible at: **`http://localhost:8080`**

> ⚠️ **Firefox Users**: If an error appears during analysis in Mozilla Firefox, refer to the [known browser issue](docker/README.md#use-thephish) and apply the recommended fix.

---

## ⚙️ Configuration

### Global Configuration — `configuration.json`

This file controls all service connections and case defaults:

```json
{
    "imap" : {
        "host"     : "imap.gmail.com",
        "port"     : "993",
        "user"     : "<your-email@gmail.com>",
        "password" : "<your-app-password>",
        "folder"   : "inbox"
    },
    "thehive" : {
        "url"    : "http://thehive:9000",
        "apikey" : "<thehive-api-key>"
    },
    "cortex" : {
        "url"    : "http://cortex:9001",
        "apikey" : "<cortex-api-key>",
        "id"     : "local"
    },
    "misp" : {
        "id" : "MISP THP"
    },
    "case" : {
        "tlp"  : "2",
        "pap"  : "2",
        "tags" : ["email", "PhishIntel"]
    }
}
```

| Parameter | Description |
|-----------|-------------|
| `imap.user` / `imap.password` | Gmail address and [App Password](https://support.google.com/accounts/answer/185833) |
| `thehive.apikey` | API key of the `org-admin` user created in TheHive |
| `cortex.apikey` | API key of the `read, analyze` user created in Cortex |
| `cortex.id` | Cortex instance name as configured in TheHive's `application.conf` |
| `misp.id` | MISP instance name as configured in TheHive's `application.conf` |
| `case.tlp` / `case.pap` | Default Traffic Light Protocol and Permissible Actions Protocol levels |

> The `cortex.id` and `misp.id` values must exactly match the `name` field in TheHive's connector configuration. They are also visible in TheHive's **About** dialog.

<img src="pictures/about_IDs.png" width="400" alt="TheHive About window showing connector IDs"/>

---

## 🖱️ Usage Guide

### Step 1 — User Submits a Suspicious Email

The user forwards the suspicious email **as an attachment in EML format** to the PhishIntel inbox. Using EML format prevents header contamination.

<img src="pictures/demo/0_do_forward.png" width="400" alt="Forward as attachment dialog"/>
<img src="pictures/demo/1_forward.png" width="400" alt="Forwarded EML email"/>

### Step 2 — Analyst Lists and Selects Emails

The analyst navigates to the PhishIntel dashboard and clicks **List Emails** to retrieve all pending submissions.

<img src="pictures/demo/2_gui_list.png" width="700" alt="Email list dashboard"/>

### Step 3 — Analysis is Initiated

Clicking **Analyze** triggers the full investigation pipeline. Progress is streamed live to the dashboard.

<img src="pictures/demo/3_start_analysis_gui.png" width="700" alt="Analysis initiated view"/>

### Step 4 — Case Created and Observables Extracted

PhishIntel creates a structured TheHive case containing three investigation tasks and all extracted observables.

<img src="pictures/demo/4_created_case_ext.png" width="700" alt="TheHive case created"/>
<img src="pictures/demo/5_tasks.png" width="700" alt="Case tasks"/>
<img src="pictures/demo/6_observables.png" width="700" alt="Extracted observables"/>

### Step 5 — User Notification Sent

The user receives an automated email confirming that their submission is under active investigation.

<img src="pictures/demo/7_mail_notification.png" width="400" alt="User email notification"/>

### Step 6 — Analyzers Run in Parallel

Cortex dispatches all configured analyzers concurrently across every observable. Progress is visible both in the PhishIntel dashboard and TheHive's live stream.

<img src="pictures/demo/9_analyzing_gui.png" width="700" alt="Live analysis progress"/>
<img src="pictures/demo/10_livestream.png" width="700" alt="TheHive live stream"/>

### Step 7 — Verdict Delivered

The verdict is computed and displayed. Three outcomes are possible:

**🔴 Malicious** — IOCs flagged, case exported to MISP, user notified:

<img src="pictures/demo/11_ioc1.png" width="700" alt="IOC flagged"/>
<img src="pictures/demo/12_created_misp_event.png" width="700" alt="MISP event created"/>
<img src="pictures/demo/17_malicious_verdict.png" width="700" alt="Malicious verdict"/>

**🟢 Safe** — Case closed, user notified:

<img src="pictures/demo/19_safe_verdict.png" width="700" alt="Safe verdict"/>

**🟡 Suspicious** — Analyst escalation required; case and final task remain open:

<img src="pictures/demo/20_suspicious_verdict.png" width="700" alt="Suspicious verdict"/>
<img src="pictures/demo/21_suspicious_task_open.png" width="700" alt="Open task for analyst"/>

---

## 🔬 Investigation Pipeline

The platform executes investigations through three sequential phases:

### Phase 1 — Ingestion & Parsing (`case_from_email.py`)

```
Raw .eml File
    │
    ├─► Parse MIME structure (headers, body, attachments)
    ├─► Extract observables via ioc-finder + custom regex
    │       ├─ URLs (with UnshortenLink pre-processing)
    │       ├─ IP Addresses
    │       ├─ Domain names
    │       ├─ Email addresses (To, From, Reply-To, CC)
    │       ├─ Attachment filenames and MIME types
    │       └─ MD5 / SHA1 / SHA256 hashes of attachments
    ├─► Apply whitelist filters (exact + regex matching)
    └─► Create TheHive case with observables + 3 tasks
```

### Phase 2 — Analysis (`run_analysis.py`)

```
TheHive Case (observables ready)
    │
    ├─► Task 1 OPEN: Send "analysis started" notification (Mailer)
    ├─► Task 1 CLOSE
    ├─► Task 2 OPEN: Dispatch all enabled Cortex analyzers
    │       ├─ IP observables  → AbuseIPDB, Shodan, MaxMind, OTX...
    │       ├─ Domain observ.  → Robtex, PassiveTotal, PhishTank, Fortiguard...
    │       ├─ URL observables → URLhaus, Urlscan.io, VirusTotal...
    │       ├─ Hash observ.    → VirusTotal, MetaDefender, FileInfo...
    │       └─ EML attachment  → Yara_2_0
    ├─► Collect all analyzer reports
    ├─► Apply level mappings from analyzers_level_conf.json
    └─► Task 2 CLOSE
```

### Phase 3 — Verdict & Attribution (`run_analysis.py` continued)

```
Aggregated Analyzer Results
    │
    ├─► Compute verdict: MAX(all observable levels)
    │       malicious > suspicious > safe > info
    │
    ├─► If MALICIOUS:
    │       ├─ Mark malicious observables as IOCs in TheHive
    │       ├─ Export case to MISP (structured threat event)
    │       └─ Task 3: Send verdict email → Close case (True Positive)
    │
    ├─► If SAFE:
    │       └─ Task 3: Send verdict email → Close case (True Positive / No Impact)
    │
    └─► If SUSPICIOUS:
            └─ Task 3 OPEN: Notify analyst → Await manual review
```

---

## 🧪 Example Investigation Scenario

> **Scenario:** A university staff member receives an email claiming to be from the IT department, asking them to click a link to "verify their credentials." They forward the email as an attachment to the PhishIntel inbox.

**Submitted Email Characteristics:**
- **From:** `it-support@university-helpdesk.net` (spoofed)
- **Subject:** `[URGENT] Verify Your University Account`
- **Body:** Contains a hyperlink to `http://bit.ly/3xUniversityLogin`
- **Attachment:** `account_verification_form.pdf`

**PhishIntel Investigation Output:**

| Observable | Type | Verdict | Analyzer |
|-----------|------|---------|---------|
| `it-support@university-helpdesk.net` | Email | 🟡 Suspicious | EmailRep, DomainMailSPFDMARC |
| `university-helpdesk.net` | Domain | 🔴 Malicious | PhishTank, Threatcrowd |
| `http://login.phishsite.ru/verify` | URL (unshortened) | 🔴 Malicious | VirusTotal, URLhaus, Urlscan.io |
| `185.220.101.45` | IP | 🔴 Malicious | AbuseIPDB, Shodan (Tor exit node) |
| `account_verification_form.pdf` | File | 🟡 Suspicious | FileInfo, YARA (macro detected) |

**Platform Actions Taken:**
1. ✅ Malicious observables flagged as IOCs in TheHive
2. ✅ Case exported to MISP with full attribute set
3. ✅ Staff member notified: email confirmed as **phishing**
4. ✅ Case closed: `True Positive — No Impact`
5. ✅ Attacker infrastructure recorded for future attribution

---

## 🔧 Analyzer Configuration

### Configuring Analyzer Levels — `analyzers_level_conf.json`

Each analyzer returns a verdict of `info`, `safe`, `suspicious`, or `malicious`. This configuration file lets you remap these levels to better reflect real-world accuracy:

```json
{
    "DomainMailSPFDMARC_Analyzer_1_1" : {
        "dataType" : ["url", "ip", "domain", "mail"],
        "levelMapping" : {
            "malicious"  : "suspicious",
            "suspicious" : "suspicious",
            "safe"       : "safe",
            "info"       : "info"
        }
    },
    "MISP_2_1" : {
        "dataType" : ["url", "ip", "domain", "mail"],
        "levelMapping" : {
            "malicious"  : "malicious",
            "suspicious" : "malicious",
            "safe"       : "safe",
            "info"       : "info"
        }
    }
}
```

> **Rationale:** `DomainMailSPFDMARC` is downgraded from `malicious` to `suspicious` because many legitimate domains lack SPF/DMARC records. Conversely, a `suspicious` MISP result is elevated to `malicious` because it means the observable has already appeared in a previously confirmed malicious case.

### Supported & Tested Analyzers

<details>
<summary>Click to expand the full list of 40+ tested analyzers</summary>

| Analyzer | Observable Types | Notes |
|----------|-----------------|-------|
| AbuseIPDB_1_0 | IP | |
| AnyRun_Sandbox_Analysis_1_0 | URL, hash | |
| CyberCrime-Tracker_1_0 | URL, domain | |
| Cyberprotect_ThreatScore_3_0 | IP, domain | |
| *DomainMailSPFDMARC_Analyzer_1_1* | domain | Started only on mail-sending domains |
| DShield_lookup_1_0 | IP | |
| EmailRep_1_0 | email | |
| FileInfo_8_0 | hash | |
| Fortiguard_URLCategory_2_1 | URL | |
| IPinfo_Details_1_0 | IP | |
| **IPVoid_1_0** | IP | Custom result handling |
| KasperskyThreatIntelligencePortal_1_0 | hash, IP, domain | |
| Maltiverse_Report_1_0 | IP, URL, hash | |
| *MISP_2_1* | all | Cross-case IOC correlation |
| MaxMind_GeoIP_4_0 | IP | |
| MetaDefenderCloud_GetReport_1_0 | hash | |
| OTXQuery_2_0 | IP, domain, hash | |
| *Onyphe_Summary_1_0* | IP | |
| PassiveTotal_* (7 analyzers) | IP, domain | |
| PhishTank_CheckURL_2_1 | URL | |
| **Pulsedive_GetIndicator_1_0** | IP, domain | Custom result handling |
| *Robtex_* (3 analyzers) | IP, domain | |
| **Shodan_Host_1_0 / History** | IP | Custom result handling |
| Shodan_DNSResolve_1_0 | domain | |
| **SpamhausDBL_1_0** | domain | Custom result handling |
| StopForumSpam_1_0 | IP, email | |
| *Threatcrowd_1_0* | IP, domain | |
| **UnshortenLink_1_2** | URL | Run first; result added as new observable |
| **URLhaus_2_0** | URL | Custom result handling |
| Urlscan_io_Scan_0_1_0 / *Search* | URL | |
| VirusTotal_GetReport_3_1 / Scan | hash, URL | |
| **Yara_2_0** | EML file | Custom YARA rules; run on attachment |

*Italic* = level remapping applied. **Bold** = custom handling in core code.

</details>

### MISP Analyzer Setup

```bash
# Required: Create a sync_user on MISP and obtain the auth key.
# Then enable and configure MISP_2_1 on Cortex with:
#   misp_url: https://your-misp-instance
#   misp_key: <sync_user_auth_key>
#   misp_verifycert: false  (for self-signed certs)
```

### YARA Analyzer Setup

```bash
# Create the YARA rules directory on the Cortex host:
mkdir -p /opt/cortex/yara_rules

# Add .yar rule files, then create the index:
echo 'include "my_rule.yar"' > /opt/cortex/yara_rules/index.yar

# Set the path in Cortex UI under Yara_2_0 configuration:
# Rules path: /opt/cortex/yara_rules
```

### Mailer Responder Setup

Configure the `Mailer` responder in Cortex with the following parameters (Gmail example):

| Parameter | Value |
|-----------|-------|
| `from` | `your-email@gmail.com` |
| `smtp_host` | `smtp.gmail.com` |
| `smtp_port` | `587` |
| `smtp_user` | `your-email@gmail.com` |
| `smtp_pwd` | `<Gmail App Password>` |

---

## 🛡️ Whitelist Management

The `whitelist.json` file prevents known-safe observables from triggering false positives. It supports multiple matching strategies:

```json
{
    "exactMatching": {
        "mail"     : [],
        "ip"       : ["127.0.0.1", "8.8.8.8", "8.8.4.4"],
        "url"      : [],
        "domain"   : ["paypal.com"],
        "filename" : [],
        "filetype" : ["application/pdf"],
        "hash"     : []
    },
    "domainsInSubdomains" : ["paypal.com"],
    "domainsInURLs"       : ["paypal.com"],
    "domainsInEmails"     : ["paypal.com"],
    "regexMatching": {
        "mail"     : [],
        "ip"       : [
            "10\\.\\d{1,3}\\.\\d{1,3}\\.\\d{1,3}",
            "172\\.16\\.\\d{1,3}\\.\\d{1,3}",
            "192\\.168\\.\\d{1,3}\\.\\d{1,3}"
        ],
        "url"      : [],
        "domain"   : [],
        "filename" : []
    }
}
```

**Key Design Decisions:**
- Private IP ranges (RFC 1918) are regex-whitelisted by default to avoid internal infrastructure false positives
- Domain whitelisting via `domainsInSubdomains` also filters all subdomains, URLs, and email addresses containing that domain
- Regex patterns are designed to prevent domain spoofing bypass (e.g., `paypal.com.attacker.com` is **not** whitelisted)
- Adding a domain to `domainsInSubdomains` is sufficient — adding it again to `exactMatching` is redundant

---

## 📸 Platform Screenshots

| View | Screenshot |
|------|-----------|
| Email List Dashboard | `pictures/demo/2_gui_list.png` |
| Analysis in Progress | `pictures/demo/9_analyzing_gui.png` |
| TheHive Case View | `pictures/demo/4_created_case_ext.png` |
| Observable List | `pictures/demo/6_observables.png` |
| Malicious Verdict | `pictures/demo/17_malicious_verdict.png` |
| Safe Verdict | `pictures/demo/19_safe_verdict.png` |
| Suspicious Verdict | `pictures/demo/20_suspicious_verdict.png` |
| MISP Event Created | `pictures/demo/12_created_misp_event.png` |
| User Email — Verdict | `pictures/demo/14_mail_result.png` |

> 📂 All screenshots are located in the `pictures/demo/` directory. Architecture and activity diagrams are in `pictures/diagrams/`.

---

## 📂 Project Structure

```
PhishIntel/
│
├── app/                              # Core application source code
│   ├── thephish_app.py               # Flask entry point + Socket.IO routes
│   ├── list_emails.py                # IMAP ingestion and email enumeration
│   ├── case_from_email.py            # Email parsing and TheHive case builder
│   ├── run_analysis.py               # Cortex orchestration and verdict engine
│   ├── ws_logger.py                  # WebSocket real-time log handler
│   ├── configuration.json            # Global service configuration
│   ├── analyzers_level_conf.json     # Analyzer output level remapping
│   ├── whitelist.json                # Observable whitelist (exact + regex)
│   ├── logging_conf.json             # Application logging configuration
│   ├── requirements.txt              # Python dependencies
│   ├── __init__.py
│   │
│   ├── static/                       # Static frontend assets
│   │   └── assets/
│   │       ├── bootstrap/            # Bootstrap CSS/JS
│   │       ├── fonts/                # Font Awesome icons
│   │       ├── img/                  # Logos (TheHive, Cortex, MISP, PhishIntel)
│   │       └── js/                   # Custom JS (thephish.js, theme.js, bs-init.js)
│   │
│   └── templates/
│       └── index.html                # Main dashboard (Jinja2 template)
│
├── docker/                           # Docker deployment configuration
│   ├── docker-compose.yml            # Full stack: TheHive + Cortex + MISP + App
│   ├── README.md                     # Detailed Docker setup guide
│   ├── cortex/
│   │   └── application.conf          # Cortex service configuration
│   ├── thehive/
│   │   └── application.conf          # TheHive service configuration
│   └── thephish_conf_files/          # Pre-filled config files for Docker
│
├── pictures/                         # Documentation images
│   ├── demo/                         # Step-by-step usage screenshots
│   ├── diagrams/                     # UML sequence and activity diagrams
│   └── about_IDs.png                 # TheHive connector ID reference
│
├── diagrams.md                       # Application logic diagrams reference
├── CONTRIBUTING.md                   # Contribution guidelines
├── CODE_OF_CONDUCT.md                # Community code of conduct
├── LICENSE                           # AGPL v3 license
└── README.md                         # This file
```

---

## 🔮 Future Enhancements

The following capabilities are planned for future development iterations:

| Enhancement | Priority | Description |
|-------------|----------|-------------|
| **ML-Based Verdict Engine** | High | Replace threshold-based verdict logic with a trained classifier (e.g., Random Forest or BERT) for more nuanced phishing detection |
| **LLM Email Analysis** | High | Integrate a large language model to perform semantic analysis of email body text for social engineering pattern detection |
| **Campaign Clustering** | High | Automatically group related phishing cases by IOC similarity to detect coordinated attack campaigns |
| **Automated Threat Attribution** | Medium | Cross-reference attacker infrastructure with known APT group TTPs via MITRE ATT&CK integration |
| **Attachment Sandboxing** | Medium | Integrate with Cuckoo Sandbox or Any.Run for dynamic behavioral analysis of suspicious attachments |
| **STIX/TAXII Export** | Medium | Export confirmed threat intelligence in STIX 2.1 format for sharing via TAXII feeds |
| **Multi-Tenancy** | Medium | Add role-based access control (RBAC) to support multiple analyst teams from a single deployment |
| **Mobile Analyst App** | Low | Develop a responsive mobile interface or PWA for on-call analyst use |
| **Phishing Simulation Module** | Low | Integrate a controlled phishing simulation capability for staff security awareness training |
| **Threat Dashboard** | Low | Add aggregate analytics views showing investigation volume, verdict distributions, and top attacker infrastructure |

---

## 🎓 Learning Outcomes

This project was developed as part of a **university-level academic cybersecurity research initiative**, with the goal of bridging theoretical knowledge and practical SOC operations. The following competencies were developed and demonstrated:

### Technical Skills Acquired

| Domain | Skills Developed |
|--------|----------------|
| **Threat Analysis** | Email header forensics, IOC extraction, observable correlation, multi-engine threat intelligence aggregation |
| **Security Tooling** | Deep integration with TheHive (case management), Cortex (analysis engine), and MISP (threat sharing platform) |
| **Secure Development** | Python 3 secure coding, REST API integration, API key management, WSGI deployment |
| **Network Security** | IMAP/SMTP protocol security, TLS, DNS analysis, passive reconnaissance techniques |
| **Malware Analysis** | YARA rule authoring, file type detection, hash-based reputation lookup, sandbox integration awareness |
| **Incident Response** | SOC workflow design, case lifecycle management, escalation logic, analyst-in-the-loop architecture |
| **DevOps & Deployment** | Docker containerization, Docker Compose orchestration, multi-service networking |
| **Full-Stack Development** | Flask web framework, Socket.IO real-time communication, Bootstrap UI, AJAX async patterns |

### Academic Relevance

This platform demonstrates applied knowledge across multiple cybersecurity domains including:
- **NIST Cybersecurity Framework** — Identify, Protect, Detect, Respond, Recover phases
- **MITRE ATT&CK Framework** — Phishing (T1566) and its sub-techniques, initial access vectors
- **Threat Intelligence** — Structured IOC management, TLP classification, MISP sharing models
- **Security Orchestration, Automation and Response (SOAR)** — Playbook-driven automated triage

---

## ⚠️ Disclaimer

> **This platform is developed strictly for academic, educational, and authorized security research purposes.**

- PhishIntel is intended to be deployed only within controlled laboratory environments, authorized corporate networks, or as part of legitimate academic research under institutional oversight.
- The platform should **never** be used to analyze emails or network artifacts without **explicit written authorization** from the relevant system owners and data subjects.
- Any use of this platform against unauthorized systems, networks, or individuals is a violation of applicable computer crime laws (including but not limited to the Computer Fraud and Abuse Act (CFAA), EU Directive 2013/40/EU, and the Indian Information Technology Act, 2000) and is strictly prohibited.
- The authors accept no liability for misuse of this platform or its outputs.
- All threat intelligence data processed by this platform should be handled in accordance with applicable data protection regulations (e.g., GDPR, PDPA).
- Third-party analyzer integrations (VirusTotal, Shodan, etc.) are subject to their own terms of service and usage limits.

---

## 📄 License

PhishIntel is released as open-source software under the **[GNU Affero General Public License v3.0 (AGPL-3.0)](./LICENSE)**.

This means you are free to use, study, modify, and distribute this software, provided that any derivative works are also released under the same license, and that the source code is made available to users who interact with the software over a network.

---

<div align="center">

### Built with 🛡️ for the cybersecurity research community

*Designed to empower analysts. Built to stop attackers.*

---

[![TheHive](https://img.shields.io/badge/Powered%20by-TheHive-orange?style=flat-square)](https://thehive-project.org/)
[![Cortex](https://img.shields.io/badge/Powered%20by-Cortex-blueviolet?style=flat-square)](https://github.com/TheHive-Project/Cortex)
[![MISP](https://img.shields.io/badge/Powered%20by-MISP-red?style=flat-square)](https://www.misp-project.org/)
[![Python](https://img.shields.io/badge/Built%20with-Python%203-blue?style=flat-square&logo=python)](https://python.org)

</div>
