# 🔐 Privileged Access Management (PAM) with PIM + Conditional Access (Microsoft Entra ID)
**Focus:** Just-In-Time Admin Access • PIM • Authentication Strengths • Admin Portal Protection • Zero Trust  
**Platform:** Microsoft Entra ID (Azure AD)  
**Outcome:** Enterprise-grade privileged access architecture + evidence pack for interviews

<img width="1536" height="1024" alt="ChatGPT Image Jan 30, 2026 at 12_45_32 PM" src="https://github.com/user-attachments/assets/ca8e0119-efce-4cae-aa10-f6ef5755992b" />

---

## 📌 Project Summary
This lab demonstrates how modern IAM teams reduce standing admin risk by implementing **Privileged Identity Management (PIM)** with **Just-In-Time (JIT)** role activation, enforced by **Conditional Access** and **phishing-resistant authentication strengths**.

Instead of keeping permanent admin access, privileged roles are assigned as **Eligible** and activated only when needed, with strong controls:
- MFA / authentication strength enforcement  
- justification + time-bound activation  
- optional approval workflow  
- full auditability using PIM + Entra logs  

---

## 🎯 What You’ll Build
✅ Eligible (not permanent) admin roles using PIM  
✅ JIT activation workflow (1 hour) with justification + MFA  
✅ Conditional Access for **Microsoft Admin Portals** only  
✅ Session hardening (sign-in frequency + no persistent browser)  
✅ Validation using Sign-in logs + PIM audit logs  
✅ Final **IAM Evidence Pack** for interviews  

---

## 🧰 Requirements
- Microsoft Entra ID tenant  
- **Entra ID P2 recommended** (PIM + Identity Protection features)  
- Authentication methods configured:
  - Microsoft Authenticator  
  - FIDO2 / Passkeys (recommended)  
  - Temporary Access Pass (optional)  
- Test account:
  - `Felipe-Admin`

---

# 🧱 PHASE 0 — Identity & Role Setup (Foundation)
**Purpose:** Remove standing admin access and move to Eligible roles.

### Step 0.1 — Confirm Admin Test Account
Ensure you have:
- `Felipe-Admin`

📸 Screenshot:

![1](https://github.com/user-attachments/assets/582ca73d-79bc-4179-a3a5-596def919781)

---

### Step 0.2 — Open Privileged Identity Management
**Path:** Entra admin center → **Privileged Identity Management**

📸 Screenshot:

<img width="1280" height="712" alt="Screenshot 2026-01-30 at 12 35 15" src="https://github.com/user-attachments/assets/8f5914fd-d3d7-45f8-923b-b92082ad838f" />

---

# 🔐 PHASE 1 — Privileged Identity Management (Core PAM Controls)
**Purpose:** Make admin access time-bound, auditable, and high assurance.

---

### Step 1.1 — Configure Role Activation Settings
**Path:** PIM → Entra roles → **Roles** → select role → **Settings**

Recommended settings:
- Activation duration: **1 hour**
- Require:
  - ✔ Multi-factor authentication  
  - ✔ Justification  
- Optional:
  - ✔ Approval  

📸 Screenshot:

![2](https://github.com/user-attachments/assets/f5b0cec6-d6e1-4e8f-a35e-e61e0ae7359d)

---

### Step 1.2 — Test Role Activation
**Path:** PIM → **My roles** → **Eligible assignments** → **Activate**

- Enter justification
- Complete MFA / phishing-resistant authentication

📸 Screenshot:

<img width="1013" height="676" alt="Screenshot 2026-01-30 at 12 39 46" src="https://github.com/user-attachments/assets/369d806b-cba1-4f0b-a63a-9cd03779dd8a" />

---

# 🧠 PHASE 2 — Conditional Access for Admin Portals
**Purpose:** Require phishing-resistant authentication for admin access.

### Step 2.1 — Create Conditional Access Policy
**Path:** Entra admin center → **Conditional Access** → **New policy**

**Policy name:**  
`CA – Admin – PIM + Phishing Resistant`

**Users:**  
- Directory roles → privileged admin roles

**Apps:**  
- Microsoft Admin Portals

**Grant:**  
- ✔ Require authentication strength  
- ✔ `Phishing-Resistant-Only`

📸 Screenshot:

![3](https://github.com/user-attachments/assets/1b8f8303-1703-4dc8-bc70-90df7915e38d)

![4](https://github.com/user-attachments/assets/f07132a1-87f0-4f1e-b112-b8fa9ce606ac)

![5](https://github.com/user-attachments/assets/e53a62f0-319b-4e9d-8604-6c85fc29bd21)

![6](https://github.com/user-attachments/assets/53ebf9bd-398c-46c2-9d30-f70e80b5e2dc)

---

# 🧱 PHASE 3 — Session Hardening (Zero Trust)
**Purpose:** Reduce token replay and persistent admin sessions.

### Step 3.1 — Configure Session Controls
Inside the admin CA policy:
- Sign-in frequency: **1 hour**
- Persistent browser session: **Never**

📸 Screenshot:

![7](https://github.com/user-attachments/assets/bbfffd03-84cf-4f36-b6a6-794273554681)


---

# 🔎 PHASE 4 — Validation & Proof
**Purpose:** Prove access is blocked until PIM activation.

### Step 4.1 — Test Before Activation
- Sign in as `Felipe-Admin`
- Attempt admin access
- Confirm limited permissions

📸 Screenshot:

![8](https://github.com/user-attachments/assets/71ff1552-d23f-4b42-93e7-94cc5e46367e)

---

### Step 4.2 — Activate Role (JIT)
- Activate admin role via PIM
- Complete phishing-resistant MFA

📸 Screenshot:

![9](https://github.com/user-attachments/assets/e8dd64e5-bd00-4870-b725-41b7372424de)

![10](https://github.com/user-attachments/assets/63530a7e-86be-4e06-b7e3-487cef5c64ce)

---

### Step 4.3 — Test After Activation
- Access admin portal successfully during activation window

📸 Screenshot:

![11](https://github.com/user-attachments/assets/21584f72-a7f1-4406-84f0-bd17811ee958)


---

### Step 4.4 — Review Sign-in Logs
**Path:** Entra → **Sign-in logs**

Capture:
- Conditional Access policy applied  
- Authentication strength enforced  
- Authentication method used  

📸 Screenshots:

![12](https://github.com/user-attachments/assets/4d762178-a9b2-4e13-90b3-e4d14a9b2111)

![13](https://github.com/user-attachments/assets/5401f21e-9b87-4bf1-8355-ada23b73e568)

---

# 📊 PHASE 5 — IAM Evidence Pack
**Purpose:** Provide audit-ready proof of PAM controls.

Evidence includes:
- PIM eligible role assignments  
- Role activation settings  
- Conditional Access admin policy  
- Session controls  
- Sign-in logs  

This evidence set is ideal for **interviews, portfolios, and SOC/IAM discussions**.

---

# ✅ Results
This lab demonstrates:
- Removal of standing admin privileges  
- Just-In-Time privileged access  
- Phishing-resistant admin authentication  
- Zero Trust session enforcement  
- Full auditability  
