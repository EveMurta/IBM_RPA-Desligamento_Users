# RPA Automations — User Governance in Corporate Systems

## Related Projects

🔒 Private Repository: `https://github.com/EveMurta/IBM_RPA_Desligamento_Users/`

## 📌 Overview

This project contains a set of RPA automations responsible for user governance across different corporate systems, covering audit, blocking, and deletion processes for inactive or terminated user accounts.

The automations implement three main workflows:

1. **Extraction of active users for auditing**
2. **Automatic blocking of terminated users in a corporate web system**
3. **Deletion of terminated users in a legacy desktop system**

All processes follow a standardized architecture with:

* Controlled initialization (bootstrap)
* Error handling with retry
* Evidence capture (logs and screenshots)
* Automatic notifications in case of failure

---

## 🎯 Objective

* Automate identity governance across multiple systems
* Ensure blocking and removal of terminated users
* Generate audit reports for active users
* Reduce security risks associated with unauthorized access
* Improve traceability and operational compliance

---

## 🛠 Technologies Used

* RPA (Desktop Automation)
* SAP GUI Scripting (conceptual)
* Corporate web systems (user administration)
* Legacy desktop application
* Relational database (terminated employees query)
* Spreadsheet automation
* AWS CLI (file synchronization)
* PowerShell
* Corporate SMTP
* Browsers (web automation)

---

## 🔄 General Process Flow

```text
Robot initialization
    ↓
Environment and variable configuration
    ↓
Sequential execution of automations:

    1. Active user extraction (audit)
    2. Blocking terminated users (web system)
    3. Deleting terminated users (desktop system)

    ↓
Log and evidence generation
    ↓
Safe process termination
```

---

## 📂 Directory Structure

```text
C:\Temp\RPA\
├── User Audit\
│   └── logs\YYYY\MM\DD\
│   └── audit_file.xlsx
├── User Blocking\
│   └── logs\YYYY\MM\DD\
├── User Deletion\
│   └── logs\YYYY\MM\DD\
│   ├── pre_execution\
│   └── post_execution\
└── evidence\
    └── error screenshots
```

---

## ⚙️ Environment Configuration

The automation uses an environment variable to control execution:

| Environment | Behavior                              |
| ----------- | ------------------------------------- |
| Production  | Execution with real systems           |
| Test        | Execution in a controlled environment |
| Others      | Default test behavior                 |

---

## 🔐 Credentials and Security

* All credentials are stored in a secure vault
* No passwords are exposed in code
* The automation uses authenticated sessions whenever possible
* System access depends on corporate permissions

---

## 📋 Automation Components

| Process       | Function                             |
| ------------- | ------------------------------------ |
| User Audit    | Extracts active users for analysis   |
| User Blocking | Disables access for terminated users |
| User Deletion | Removes accounts from legacy systems |

---

## 🧩 Process Details

### 1. User Audit

* Queries the active user database
* Filters records by last access
* Generates spreadsheet reports
* Exports data for external storage

---

### 2. User Blocking

* Queries the terminated employees database
* Accesses the web system administrative console
* Locates corresponding users
* Executes blocking with operational justification
* Records execution logs

---

### 3. User Deletion

* Queries the terminated employees database
* Accesses the legacy desktop system
* Locates users in the graphical interface
* Performs permanent deletion
* Generates export files before and after the operation
* Synchronizes evidence to external storage

---

## 🚨 Error Handling

* Configured maximum number of attempts (automatic retry)
* Screenshot capture on failures
* Detailed step-by-step log recording
* Automatic notifications in case of critical errors
* Safe execution shutdown when the failure limit is reached

---

## 📝 Logs and Evidence

The automation generates:

* Structured logs by date
* Error screenshots
* Execution reports
* Processing history
* Before/after operation evidence

---

## 🔧 Required Dependencies

* Corporate identity and access systems
* Employee database
* Installed RPA tools
* Access to administrative web applications
* Legacy desktop application
* Spreadsheet automation tool
* File synchronization tool

---

## 🖥 Infrastructure Requirements

* Windows environment
* Resolution compatible with interface automation
* Updated browser
* Installed corporate applications
* Administrative permissions in target systems

---

## 🔐 Operational Security

* Execution controlled by user permissions
* Mandatory use of secure credentials
* No sensitive data stored in code
* Full audit trail of executed actions
* Separation between execution environments

---

## 👥 Teams Involved

* RPA Automation Team
* Information Security Team
* Access Governance Team
* Systems Infrastructure Team
* Internal Audit Team

---

## 📄 License

Internal corporate use only. Redistribution without authorization is prohibited.
