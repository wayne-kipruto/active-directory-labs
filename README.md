# Identity Management & Security Lab (Windows Server 2019)

## 📌 Project Overview
This project demonstrates the deployment of an Enterprise Identity Management infrastructure using **Windows Server 2019**. The goal was to simulate a corporate environment (`rorizzi.local`), configure an **Active Directory Domain Controller**, and implement strict **Group Policies (GPO)** to secure end-user workstations.

This lab validates core System Administration skills including **IAM (Identity & Access Management)**, **DNS Configuration**, and **Security Policy Enforcement**.

---

## 🛠️ Tech Stack & Tools
* **Hypervisor:** Oracle VirtualBox
* **Operating System:** Windows Server 2019 Standard (Desktop Experience)
* **Network:** Internal Virtual Network (Isolated Environment)
* **Roles:** Active Directory Domain Services (AD DS), DNS
* **Protocol:** LDAP, IPv4

---

## 🏗️ Architecture & Topology
* **Domain Name:** `rorizzi.local`
* **Domain Controller:** `DC1` (Static IP: `192.168.10.10`)
* **Organizational Units (OUs):**
    * `IT_Department` (Admin Privileges)
    * `Sales_Department` (Restricted Access)
    * `Finance_Department` (Standard Access)

---

## 🚀 Key Implementations

### 1. Domain Controller Deployment
* Promoted `DC1` to a primary Domain Controller.
* Configured a **New Forest** structure for Rorizzi Digital Services.
* Established a static addressing scheme to ensure DNS stability.

### 2. User & Group Management
* Designed a hierarchical **Organizational Unit (OU)** structure to separate departments.
* Created user accounts:
    * **Admin:** `Wayne Admin` (IT Dept - Unrestricted)
    * **User:** `Beatrice Wanza` (Sales Dept - Restricted)
    *  * **User:** `Jared Musyoka` (Finance Dept - Restricted)

### 3. Security Hardening (Group Policy)
* Created a custom **Group Policy Object (GPO)** named `Block_Control_Panel`.
* **Policy Rule:** `User Configuration > Admin Templates > Control Panel > Prohibit Access`.
* **Target:** Linked specifically to the `Sales_Department` OU.
* **Result:** Users in the Sales department are technically blocked from accessing settings that could compromise system stability.

---

## 📸 Proof of Concept (Screenshots)

### 1. AD DS Dashboard
*Verifying the Active Directory and DNS services are running healthy.*
![AD DS Dashboard](AD_DS_Dashboard.png)

### 2. Organizational Structure
*Showing the custom OUs and Users created for the Rorizzi domain.*
![AD Structure](AD_Users.png)

### 3. Group Policy Enforcement
*Evidence of the GPO configured to block Control Panel access.*
![GPO Settings](GPO_Restricted_Access.png)

---

## 🧠 Key Takeaways
* **Identity Management:** Successfully centralized user credentials using Active Directory.
* **Least Privilege Principle:** Applied restrictive policies to specific departments while allowing IT admins full access.
* **Troubleshooting:** Managed DNS loopback settings (`127.0.0.1`) to ensure the DC could resolve its own domain queries.

---
*Project maintained by **Wayne Kipruto** - Network Engineer*
