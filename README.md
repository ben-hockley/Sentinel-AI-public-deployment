# 🛡️ SentinelAI

Detects AI tools and services in your browser, collects metadata, and warns about potential data exposure risks.

SentinelAI is a privacy-first browser extension built for organizations and individuals to monitor and manage web security when interacting with AI services. It scans web pages in real time for AI tool usage across 60+ known services, collects metadata about interactions, and provides tiered risk warnings to protect against unintentional data exposure.

---

## 📑 Table of Contents

- [Project Overview](#-project-overview)
  - [Key Features](#key-features)
  - [Technology Stack](#technology-stack)
- [Installation \& Setup](#-installation--setup)
  - [Prerequisites](#prerequisites)
  - [Cloning the Repository](#cloning-the-repository)
  - [Loading the Extension](#loading-the-extension)
    - [Google Chrome](#google-chrome-)
    - [Microsoft Edge](#microsoft-edge-)
- [Getting Started](#-getting-started)
  - [Accessing the Extension in Chrome](#accessing-the-extension-in-chrome-)
  - [Accessing the Extension in Edge](#accessing-the-extension-in-edge-)
- [Usage](#-usage)
  - [Accounts](#4a-accounts)
  - [Extension Popup Interface](#4b-extension-popup-interface)
  - [Threat Detection Features](#4c-threat-detection-features)
  - [Organizations](#4d-organizations)
- [Contributing](#-contributing)
- [Credits \& Acknowledgements](#-credits--acknowledgements)

---

## 🔍 Project Overview

SentinelAI is a **Manifest V3 browser extension** that provides real-time detection of AI tools and services as you browse the web. It is designed for both individual privacy-conscious users and organizations that need to manage their team's exposure to AI services.

The extension works silently in the background, scanning every page you visit for embedded AI tools, direct AI service usage, and sensitive data contexts. When a threat is detected, SentinelAI provides clear, actionable warnings with risk-level indicators and safe redirect options.

### Key Features

- 🔍 **Real-Time AI Detection** — Automatically identifies 60+ AI services and embedded AI tools on web pages using domain matching, script scanning, DOM selectors, and network interception.
- 📊 **Metadata Collection** — Tracks all AI tool detections locally with timestamps, risk levels, detection types, and page context. All data is stored locally with a 30-day rolling retention policy.
- ⚠️ **Tiered Risk Warnings** — Alerts users with risk levels from LOW to CRITICAL, including full-page warning overlays for high-risk threats and non-intrusive banners for lower-severity detections.
- 🛡️ **Trusted Domain Redirects** — Encourages Users to redirect to safer alternatives.
- 🔒 **Organization Management** — Admins can create organizations, generate invite codes, monitor team member threat metrics, and export analytics as CSV.
- 👤 **Optional Authentication** — Tiered login system with guest, registered user, and admin roles. All passwords are hashed with bcrypt.

### Technology Stack

[![HTML](https://img.shields.io/badge/HTML-%23E34F26.svg?logo=html5&logoColor=white)](#)
[![CSS](https://img.shields.io/badge/CSS-639?logo=css&logoColor=fff)](#)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=000)](#)
[![JSON](https://img.shields.io/badge/JSON-000?logo=json&logoColor=fff)](#)
[![Google Chrome](https://img.shields.io/badge/Google%20Chrome-4285F4?logo=GoogleChrome&logoColor=white)](#)
[![Claude](https://img.shields.io/badge/Claude-D97757?logo=claude&logoColor=fff)](#)
[![GitHub](https://img.shields.io/badge/GitHub-%23121011.svg?logo=github&logoColor=white)](#)
[![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?logo=supabase&logoColor=fff)](#)
[![Postgres](https://img.shields.io/badge/Postgres-%23316192.svg?logo=postgresql&logoColor=white)](#)

---

## 📥 Installation & Setup

### Prerequisites

- **Git** — Required to clone the repository. [Download Git](https://git-scm.com/downloads)
- **Google Chrome** or **Microsoft Edge** — The extension is built and tested for these browsers.

> **Note:** SentinelAI may work on other Chromium-based browsers (e.g., Brave, Opera, Vivaldi), but this has not been confirmed. Use at your own discretion.

### Cloning the Repository

Open a terminal and run the following commands:

```bash
git clone https://github.com/Harris9660/SentinelAI.git
cd SentinelAI
```

### Loading the Extension

#### Google Chrome [![Google Chrome](https://img.shields.io/badge/Google%20Chrome-4285F4?logo=GoogleChrome&logoColor=white)](#)

1. Open Google Chrome and navigate to `chrome://extensions/` in the address bar.
2. Enable **Developer mode** using the toggle in the top-right corner.
3. Click the **"Load unpacked"** button.
4. Navigate to and select the `sentinelai-extension` folder inside the cloned repository.

![Chrome Developer Mode](screenshots/chrome-developer-mode.png)

#### Microsoft Edge [![Microsoft Edge](https://custom-icon-badges.demolab.com/badge/Microsoft%20Edge-2771D8?logo=edge-white&logoColor=white)](#)

1. Open Microsoft Edge and navigate to `edge://extensions/` in the address bar.
2. Enable **Developer mode** using the toggle on the left-hand panel.
3. Click the **"Load unpacked"** button.
4. Navigate to and select the `sentinelai-extension` folder inside the cloned repository.

![Edge Developer Mode](screenshots/edge-developer-mode.png)

---

## 🚀 Getting Started

Once the extension is loaded, you need to access it from your browser toolbar.

### Accessing the Extension in Chrome [![Google Chrome](https://img.shields.io/badge/Google%20Chrome-4285F4?logo=GoogleChrome&logoColor=white)](#)

1. Click the **puzzle piece icon** (Extensions) in the Chrome toolbar.
2. Find **"AI Detector — SentinelAI"** in the list and click the **pin icon** to keep it visible in your toolbar.
3. Click the **SentinelAI icon** in your toolbar to open the extension popup.

![Chrome Pin Extension](screenshots/chrome-pin-extension.png)

### Accessing the Extension in Edge [![Microsoft Edge](https://custom-icon-badges.demolab.com/badge/Microsoft%20Edge-2771D8?logo=edge-white&logoColor=white)](#)

1. Click the **puzzle piece icon** (Extensions) in the Edge toolbar.
2. Find **"AI Detector — SentinelAI"** in the list and click the **eye icon** to show it in your toolbar.
3. Click the **SentinelAI icon** in your toolbar to open the extension popup.

![Edge Pin Extension](screenshots/edge-pin-extension.png)

---

## 🧭 Usage

### 4a. Accounts

SentinelAI supports an optional tiered authentication system. **You can use the extension as a guest without creating an account** — all threat detection features work without an account.

#### Creating an Account

1. Click the **SentinelAI icon** in your browser toolbar to open the popup.
2. Click the **"📝 Register"** button to open the registration form.
2. Enter your **email**, **username**, and **password** (minimum 8 characters).
3. Click the **"✅ Submit"** button to create your account.

![Register Account](screenshots/register-account.png)

#### Logging In

1. Click the **SentinelAI icon** in your browser toolbar.
2. In the Account section, Enter your **email** and **password**.
3. Click **"🔑 Login"** to sign in.
4. Alternatively, click **"Continue as Guest"** to skip authentication.

![Login Screen](screenshots/login-screen.png)

> **🔒 Password Security:** All passwords are hashed using **bcrypt** (salt rounds: 10) before storage. Plaintext passwords are never stored or transmitted. Sessions are stored locally in `chrome.storage.local`.

#### User Roles

| Role | Capabilities |
|------|-------------|
| **Guest (Anonymous)** | Full AI detection, risk warnings, local data storage |
| **Registered User** | All Guest privelidges + Join Organizations |
| **Admin** | All User privelidges + Create organizations and view team metrics |

### 4b. Extension Popup Interface

The SentinelAI popup provides a centralized dashboard for monitoring AI detections and managing your settings.

![Extension Popup Interface](screenshots/popup-interface.png)

The popup interface includes the following features:

- **Status Badge** — Displays the current threat level for the active page (Safe, Low, Medium, High, or Critical).
- **Current Page Status** — Shows the domain you are currently visiting and a summary of any AI detections.
- **Statistics Dashboard** — Displays key metrics including:
  - Total detections (all-time)
  - Current session detection count
  - High-risk threat count
  - Critical threat count
- **Recent Activity Log** — A timeline of recently detected AI tools and services.
- **Settings Panel** — Provides options to:
  - Toggle the extension on or off
  - Toggle warning overlays on or off
  - Export detection history as JSON
  - Clear all detection history

### 4c. Threat Detection Features

#### How Threat Detection Works

SentinelAI uses multiple detection methods to identify AI tools and services:

1. **Domain Matching** — Checks if you navigate directly to known AI service domains (e.g., ChatGPT, Claude, Gemini, Copilot).
2. **Script & Iframe Scanning** — Scans page source for embedded AI SDKs, widgets, and API scripts.
3. **DOM Selector Detection** — Identifies AI-related UI elements such as chatbot buttons, assistant panels, and AI-labelled components.
4. **Window Globals Detection** — Checks for AI JavaScript APIs loaded into the page context.
5. **Network Interception** — Monitors fetch and XHR requests to known AI API endpoints.
6. **Sensitive Context Analysis** — Detects when AI tools are present on pages with sensitive content (passwords, financial data, medical information, government sites).

#### Real-Time Monitoring

The extension runs automatically in the background. As you browse, it continuously scans each page for AI tool indicators and escalates the risk level based on the number and type of signals detected.

#### Types of Threats Detected

SentinelAI uses a tiered risk system with four levels:

| Risk Level | Description | Warning Type |
|-----------|-------------|-------------|
| **LOW** | Minor AI presence detected (e.g., analytics scripts) | Non-intrusive notification |
| **MEDIUM** | Moderate AI tool detected (e.g., embedded chatbot) | Non-intrusive popup banner |
| **HIGH** | Direct AI service usage detected | Full-page warning overlay |
| **CRITICAL** | AI tool on a sensitive page (banking, medical, government) | Full-page warning overlay (non-dismissible) |

**Full-Page Warning Overlay (High/Critical):**

When a HIGH or CRITICAL risk is detected, a full-page warning overlay appears with:
- A visual risk-level meter
- Information about the detected AI tool
- A **"Redirect to Trusted Domain"** button that redirects to a safe alternative
- A **"Continue Anyway"** option (with surveillance notice - high risk activity for users will be visible to their admin)
- A **"Learn More"** link for additional information about the risk of AI to secure data.
- An opttion to download [Llama](https://www.llama.com/llama-downloads/), a safer local AI tool.


![Threat Warning Overlay](screenshots/threat-warning-overlay.png)

**Non-Intrusive Popup (Low/Medium):**

For lower-severity detections, a small banner notification is displayed without blocking page content, this informs the user of a low-level threat whilst allowing them to continue at their own discretion.

![Low Severity Notification](screenshots/low-severity-notification.png)

### 4d. Organizations

Organizations allow administrators to monitor and manage their team's AI exposure across the organization. Admins can create organizations, invite team members, and view aggregated threat analytics.

#### Creating an Organization

> **Note:** You must be logged in as a registered admin to create an organization.

1. Log in to SentinelAI through the extension popup.
2. Click **"⚙️ Manage Organization"**
3. Enter your desired **organization name**.
4. Click **"🏢 Create Organization"** — you will automatically become the admin.
5. An **8-character alphanumeric invite code** will be generated for you to share with your team.

![Manage Organizations>](screenshots/manage-org.png)

![Organization Creation Form](screenshots/org-creation-form.png)

#### Getting an Invite Code

After creating an organization, your invite code will be displayed on the organization dashboard. Share this code with your team members so they can join your organization.

#### Joining an Organization

1. Log in to SentinelAI through the extension popup.
2. In the popup interface, locate the **"Join Organization"** section.
3. Enter the **invite code** provided by your organization admin.
4. Click **"Join"** to become a member of the organization.

![Join Organization Interface](screenshots/org-join-interface.png)

#### Managing Organizations (Admin Features)

As an organization admin, you have access to the organization management dashboard.

**Organization Dashboard:**

The dashboard provides an overview of your organization, including the number of members and overall threat metrics.

![Organization Dashboard](screenshots/org-dashboard.png)

**User Management:**

View all members of your organization, their usernames, and individual threat statistics.

**Viewing User Stats:**

The metrics table displays per-user statistics including:
- Total threats visited (all-time)
- Threats visited this week
- High-risk threat count
- Critical threat count
- Last activity timestamp

The table is sortable by any column for easy analysis.

**Viewing Organization-Wide Threat Analytics:**

Admins can view aggregated threat analytics across the entire organization and export the data as a CSV file for further analysis.

---

## 🤝 Contributing

We welcome contributions to SentinelAI! Here is the recommended development workflow:

1. **Create an Issue** — Before starting work, [open an issue](https://github.com/Harris9660/SentinelAI/issues/new) describing the bug or feature you want to work on.

2. **Create a Branch** — Create a new branch from `main` for your issue, where you will put your changes.

[![Create branch from issue](screenshots/issue-branch.png)]

3. **Checkout into your branch** - In the terminal, checkout into your branch:
  ```bash
   git checkout <branch_name>
  ```

3. **Make Your Changes** — Implement your changes.

4. **Test for Errors** — Verify that your changes work correctly and do not break existing functionality. Load the extension in your browser and test all affected features.

5. **Submit a Merge Request** — Commit and push your changes and open a pull request to `main`:

  ```bash
  git add *
  git commit -m "my new feature"
  git push
  ```
   
  Then open a pull request on GitHub, describing your changes and linking the related issue.
  [![Pull request](screenshots/pull-request.png)]

> **💡 Tip:** Keep your pull requests focused and small. It's easier to review and merge smaller, well-scoped changes.

---

## 🏆 Credits & Acknowledgements

### Contributors

- **Ben Hockley**
- **Harris Leung**
- **Dylan Warlow**
- **Waung Kwong Chan**

### Acknowledgements

- [Shields.io](https://shields.io/) — For the README badges used throughout this documentation.
- [Claude](https://claude.ai/) by Anthropic — AI assistance during development.
- [Google Chrome Extensions Documentation](https://developer.chrome.com/docs/extensions/) — Reference for Manifest V3 extension development.

---

**Note:** This extension is designed to enhance privacy awareness. Always review the privacy policies of any AI services you use.


#   S e n t i n e l - A I - p u b l i c - d e p l o y m e n t  
 