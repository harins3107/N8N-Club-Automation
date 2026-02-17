# 🚀 Blog Feed & Club Event Automation System (n8n)

A fully automated **club event management and blog feed system** built using **n8n automation workflows**, designed to streamline event collection, processing, publishing, and multi-channel notifications.

This project was developed collaboratively under the **Binary Club**, where each member contributed a specialized module that was later integrated into one production-ready workflow system.

---

## 📌 Project Overview

Managing club events manually across forms, social media, websites, calendars, and notifications is time-consuming and error-prone.

This project solves that problem by creating an **end-to-end automation pipeline** that:

* Collects event data from structured sources
* Processes and organizes event feeds
* Generates automated social content
* Sends notifications across platforms
* Syncs with calendars
* Maintains centralized event storage

All workflows are built using **n8n**, enabling low-code automation with scalable backend logic.

---

## 🧠 Key Features

### 📥 Event Data Collection

* Automated intake from:

  * Google Forms
  * Gmail messages
* Stores all event details in a centralized database (Google Sheets)
* Eliminates manual data entry

### ⚙️ Event Processing Engine

* Chronological sorting of events
* Category-based grouping (Tech, Cultural, Sports, Academic)
* Time-window filtering (upcoming events)
* Feed generation for dashboards and websites

### 🧾 Automated Content Generation

* Dynamic Instagram captions with smart hashtags
* WhatsApp-ready announcement formatting
* Professional, consistent messaging templates

### 📣 Notification System

* WhatsApp broadcast messages
* Automated email alerts
* Weekly digest notifications
* Event update & cancellation detection

### 📅 Calendar Automation

* Automatic Google Calendar event creation
* Real-time updates from sheets
* Cancellation monitoring and handling

### 🔄 Workflow Integration

* Modular architecture
* Individual workflows merged into one unified system
* Fully automated execution via triggers and schedules

---

## 🏗️ System Architecture

```
Google Forms / Gmail
        ↓
 Google Sheets (Central Storage)
        ↓
Event Processing Module
        ↓
 ┌───────────────┬───────────────┬───────────────┐
 │ Instagram Bot │ WhatsApp Bot  │ Calendar Sync │
 └───────────────┴───────────────┴───────────────┘
        ↓
 Website / Blog Feed / Notifications
```

---

## 🧩 Modules & Contributions

### 1️⃣ Event Ingestion & Feed Processing

**Contributor:** Maitryee Suresh

Responsibilities:

* Centralized event storage strategy
* Feed processing algorithms
* Sorting, grouping, and filtering logic
* Documentation and developer testing workflows

Outputs:

* Chronological event list
* Category feeds
* Upcoming event feeds

---

### 2️⃣ Data Collection Module

**Contributor:** Dipesh Raj

Responsibilities:

* Google Forms data ingestion
* Gmail integration for optional event inputs
* Structured event database creation

Highlights:

* Simplified workflow by removing scraping layers
* Reliable structured data pipeline

---

### 3️⃣ Social Media Automation (Instagram + WhatsApp)

**Contributor:** Harini V K

Features:

* Instagram caption auto-generation
* Dynamic hashtag generation
* WhatsApp formatted event announcements
* Integration with Instagram Graph API and WhatsApp Cloud API

Impact:

* Reduced posting effort from ~100 minutes to ~5 minutes per event

---

### 4️⃣ Notifications & Scheduling Module

**Contributors:** Trisha Didwania & Sabarish Raj G K

Features:

* Scheduled workflows
* Calendar event monitoring
* Email notifications
* Event cancellation detection
* Weekly digest reminders

---

### 5️⃣ Workflow Integration & Leadership

**Backend Team Lead:** Srisha Patra

Responsibilities:

* Project planning & work distribution
* Workflow standardization
* Integration of all JSON workflows
* Debugging, testing, and final deployment

---

## 🧰 Tech Stack

* **Automation Platform:** n8n
* **Database:** Google Sheets
* **Messaging:** WhatsApp Cloud API
* **Social Media:** Instagram Graph API
* **Email:** Gmail API
* **Calendar:** Google Calendar API
* **Hosting:** Docker (self-hosted n8n)

---

## 🔄 Workflow Execution Flow

1. Event submitted via Google Form
2. Data stored in Google Sheets
3. Feed processing module organizes events
4. Instagram & WhatsApp content generated
5. Notifications sent automatically
6. Calendar events created/updated
7. Changes monitored continuously

---

## ⚡ How to Run This Project

### 1️⃣ Prerequisites

* n8n (self-hosted or cloud)
* Google account APIs enabled
* Meta Developer account
* WhatsApp Business API access
* Docker (recommended)

### 2️⃣ Setup Steps

1. Clone repository

```bash
git clone https://github.com/yourusername/your-repo.git
```

2. Import n8n workflow JSON files

3. Configure credentials:

   * Google Sheets
   * Google Calendar
   * Gmail
   * Facebook Graph API
   * WhatsApp API

4. Update:

   * Instagram Business Account ID
   * WhatsApp Phone Number ID

5. Activate workflows

---

## 🧪 Testing Checklist

* [ ] Form submission triggers workflow
* [ ] Data appears correctly in Google Sheets
* [ ] Instagram caption generated properly
* [ ] WhatsApp message formatted correctly
* [ ] Calendar events created
* [ ] Email notifications sent
* [ ] Cancellation triggers work

---

## 📊 Project Timeline

| Phase               | Date            |
| ------------------- | --------------- |
| Work Distribution   | Oct 12, 2025    |
| Module Research     | Oct 19, 2025    |
| Development Start   | Oct 23, 2025    |
| Module Completion   | Dec 14, 2025    |
| Integration         | Dec 15–19, 2025 |
| Final Documentation | Dec 31, 2025    |

---

## 🎯 Learning Outcomes

* Workflow automation design
* API integration & OAuth authentication
* Event-driven architecture
* Modular backend design
* Team collaboration in real projects
* Debugging complex automation systems
* Docker-based self-hosting

---

## ⚠️ Challenges Faced

* Workflow integration conflicts
* Authentication and token expiry
* Data format mismatches between services
* Execution ordering issues

Solutions:

* Standardized node naming
* Unified data schema
* Structured debugging pipelines

---

## 📚 Future Improvements

* Web dashboard for event analytics
* AI-generated event summaries
* Auto website publishing via CMS API
* Role-based admin controls
* Event recommendation system

---

## 👥 Team Members

* Srisha Patra — Backend Team Lead
* Maitryee Suresh — Feed Processing
* Dipesh Raj — Data Collection
* Harini V K — Social Automation
* Trisha Didwania — Notifications
* Sabarish Raj G K — Calendar & Notifications

---

## 🏆 Final Outcome

A **fully integrated production-ready automation system** that reduces manual work, improves communication speed, and creates a scalable foundation for club event management.

Just say the word 👍.

