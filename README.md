# 💼 sf30-talentbridge

> 30-day Salesforce challenge: building a recruitment app for **TalentBridge**,
> a fictional IT staffing agency in Hyderabad 🇮🇳

![Progress](https://img.shields.io/badge/progress-2%2F30%20days-00A1E0?style=flat-square&logo=salesforce&logoColor=white)
![Org](https://img.shields.io/badge/org-Developer%20Edition-032D60?style=flat-square)

## 🗺️ Progress

| Day | Topic | Status |
|:---:|---|:---:|
| 1 | Meet Your Client: TalentBridge | ✅ |
| 2 | Job Openings | ✅ |

---

## 📓 Learning log

### 🏢 Day 1 — Meet Your Client: TalentBridge

**🛠️ What I built**
- Set up my free Salesforce org (Developer Edition)
- Set my time zone to Asia/Kolkata 🕐
- Created TalentBridge's first two clients as Accounts: **Nimbus Software** and **Orbit Fintech**

**💡 Learned:** The Account object is the core of the app, because it stores the
client companies that hire through the agency. Jobs and placements will be
linked to these Accounts later.

**⭐ Bonus:** Data storage is in `Setup > Data > Storage Usage`. My Developer Edition
limit is **5 MB data / 20 MB files**. A staffing agency should care because candidate
records and CVs grow fast, extra storage is expensive, and personal data shouldn't
be kept forever.

---

### 📋 Day 2 — Job Openings

**🛠️ What I built**
- Custom object **Job Opening** (`Job_Opening__c`) with its own tab 💼
- `Client__c`: a Lookup to Account, so every job is linked to a client company
- `Status__c`: a picklist (Open / On Hold / Closed) that defaults to Open
- `Min_Experience__c`: a number field for years of experience
- 3 job openings and an **Open Jobs** list view

**💡 Learned:** A Lookup to Account automatically gives each client a related list
of its job openings, so every opening is linked to its client in one place.

**⭐ Bonus:** A field's **label** is what users see on screen and can be changed
anytime. Its **API name** (e.g. `Min_Experience__c`) is what code, formulas and
integrations use, so changing it later can break things.

---

📢 Following along on LinkedIn with **#PermiesIntelliSF30**
