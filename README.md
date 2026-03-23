# 🤖 n8n AI Automation — Complete Learning Guide

> A structured, beginner-to-intermediate reference for understanding AI Automation concepts and setting up n8n workflows from scratch.

---

## 📋 Table of Contents

1. [Automation vs AI Automation](#1-automation-vs-ai-automation)
2. [Types of AI Automation](#2-types-of-ai-automation)
3. [Why n8n?](#3-why-n8n)
4. [n8n Platform Setup Types](#4-n8n-platform-setup-types)
5. [Local Setup](#5-local-setup)
6. [Self-Host n8n (VPS)](#6-self-host-n8n-vps)
7. [Production Setup (n8n.io)](#7-production-setup-n8nio)
8. [n8n Application First Page Tour](#8-n8n-application-first-page-tour)
9. [Canvas Editor Tour](#9-canvas-editor-tour)
10. [n8n Node Tour](#10-n8n-node-tour)
11. [Sticky Notes & Docs](#11-sticky-notes--docs)
12. [Keyboard Shortcuts](#12-keyboard-shortcuts)

---

## 1. Automation vs AI Automation

Understanding the difference between traditional automation and AI-powered automation is the foundation of everything in n8n.

### 🔵 Regular Automation

Rule-based, static, and predictable. You define every instruction in advance.

**Example:**
> Schedule a "Good Morning" motivational message to be sent at **6:00 AM every day for 365 days** using a pre-filled Excel sheet or scheduling tool.

- The message content is **fixed** — no variation, no intelligence.
- Requires **manual setup** for every change.
- Works exactly as programmed, nothing more.

### 🟢 AI Automation

Intelligent, adaptive, and context-aware. AI makes decisions dynamically — **without human intervention**.

**Same example, upgraded:**
> Send a "Good Morning" motivational message at 6:00 AM every day for 365 days — but now the AI **decides the content** based on day of week, user mood patterns, recent events, or personalisation history.

| Feature | Automation | AI Automation |
|---|---|---|
| Decision-making | Manual / rule-based | AI-driven |
| Content | Static | Dynamic |
| Personalisation | None | Full |
| Human involvement | High | Minimal to none |
| Prediction / Analysis | ❌ | ✅ |

---

## 2. Types of AI Automation

There are three major paradigms used in enterprise and personal automation workflows:

### 2.1 ETL — Extract, Transform, Load

A data pipeline pattern for moving and reshaping data between systems.

```
[Source DB] ──► Extract ──► Transform (clean, map, enrich) ──► Load ──► [Target DB]
```

- **Extract** — Pull raw data from a source (database, API, file)
- **Transform** — Clean, validate, reshape, or enrich the data
- **Load** — Push the processed data into a destination system

**Common use cases:** Data warehousing, analytics pipelines, CRM sync

---

### 2.2 UI Automation

Automates interactions with graphical user interfaces — simulating mouse clicks, keyboard inputs, and browser actions.

| Tool | Type | Use Case |
|---|---|---|
| **PyAutoGUI** | Desktop GUI automation | Control mouse & keyboard on any app |
| **Playwright** | Browser automation | Web scraping, form filling, testing |

**Common use cases:** Screen scraping, automated form submissions, regression testing

---

### 2.3 API Automation

Connects applications programmatically through HTTP-based interfaces.

```
Flask App (Backend) ──► HTTP Request ──► n8n Webhook/Node ──► Workflow triggered
```

- **Flask → HTTP** — Expose Python logic as REST API endpoints
- n8n can listen to these endpoints via **Webhook nodes** and trigger workflows

**Common use cases:** Backend-to-workflow integration, real-time event triggering, microservice orchestration

---

## 3. Why n8n?

n8n (pronounced *"nodemation"*) is an open-source workflow automation tool that stands out from the competition.

### ✅ Key Advantages

| Feature | Details |
|---|---|
| 🔓 **Open Source** | MIT licensed — self-host freely, inspect the code, contribute |
| 🖱️ **Drag & Drop Nodes** | Visual canvas editor with LangChain built-in for AI workflows |
| 💰 **Low Cost** | Self-host option makes it far cheaper than SaaS alternatives |
| 🏆 **Most Flexible** | Greater customisation vs Make, Zapier, and Pabbly |

### 🆚 Comparison with Competitors

| Platform | Pricing | Flexibility | Self-host | AI/LangChain |
|---|---|---|---|---|
| **n8n** | Low (self-host free) | ⭐⭐⭐⭐⭐ | ✅ | ✅ Built-in |
| Make (Integromat) | Medium–High | ⭐⭐⭐ | ❌ | Limited |
| Zapier | High | ⭐⭐ | ❌ | Limited |
| Pabbly | Medium | ⭐⭐ | ❌ | Basic |

> 💡 **Bottom line:** n8n gives you the power of enterprise automation with the freedom of open source.

---

## 4. n8n Platform Setup Types

Choose the right setup based on your **budget**, **security needs**, and **scale**.

| # | Setup Type | Cost | Best For |
|---|---|---|---|
| 4.1 | **Local** | Free | Learning, development, testing |
| 4.2 | **Self-Host (VPS)** | ~₹800–999/month | Production + cost control ⭐ |
| 4.3 | **n8n.io (Cloud)** | ₹2,000+ /month (+ GST) | Managed, no-ops production |

> ⭐ **Recommended:** Self-host on a VPS (Hostinger KVM2) — best balance of cost, control, and uptime.

---

## 5. Local Setup

Ideal for getting started quickly. Your data stays on your machine and there are zero hosting costs.

### Prerequisites

- A computer running macOS, Windows, or Linux
- Internet connection for initial install

### Steps

**Step 1 — Install Node.js**

Download and install from the official site:
```
https://nodejs.org
```
Verify the installation:
```bash
node -v
npm -v
```

**Step 2 — Install n8n globally**

```bash
npm install n8n -g
```

**Step 3 — Start n8n**

```bash
n8n
```

n8n will start and be accessible at:
```
http://localhost:5678
```

> 🔐 **Data security:** With local setup, all workflow data, credentials, and executions stay on your machine — nothing leaves your system.

---

## 6. Self-Host n8n (VPS)

The **recommended setup** for anyone running n8n beyond personal learning. Gives you a publicly accessible, always-on instance at a fraction of the n8n.io cost.

### Provider: Hostinger KVM2

**Approximate cost:** ₹999/month

### Step-by-Step Setup

```
hostinger.com
  └── My Account
        └── Login with Gmail
              └── Update your account information
                    └── VPS Section
                          └── KVM VPS
                                └── Select OS
                                      └── Applications
                                            └── n8n
                                                  └── Set root password
                                                        └── KVM2 Plan (₹999/month)
                                                              └── Choose payment method
                                                                    └── VPS Server dashboard
                                                                          └── Manage App
                                                                                └── ✅ n8n opens in browser
```

### Quick Reference

| Step | Action |
|---|---|
| 1 | Go to [hostinger.com](https://hostinger.com) → Login |
| 2 | Navigate to **VPS → KVM VPS** |
| 3 | Select OS and choose **Application: n8n** |
| 4 | Set a strong root password |
| 5 | Select **KVM2** plan and complete payment |
| 6 | From VPS dashboard → **Manage App** |
| 7 | n8n cloud service opens — ready to use ✅ |

> 💡 **Tip:** KVM2 provides dedicated resources, ensuring n8n runs reliably even with multiple active workflows.

---

## 7. Production Setup (n8n.io)

The fully managed cloud option. No server setup required — but comes at a premium.

**Cost:** ₹2,000+ per month (+ GST)

### Steps

1. Go to [n8n.io](https://n8n.io)
2. Sign in with your email ID
3. You land directly on the **Canvas** (workflow editor)
4. Click **Create Workflow** to begin

> ✅ Best for teams or companies that need SLAs, uptime guarantees, and zero DevOps overhead.

---

## 8. n8n Application First Page Tour

Once n8n is running (any setup), here's what you'll find on the main dashboard:

| Section | Description |
|---|---|
| 📊 **Overview** | Summary of active workflows, recent executions, and system health |
| ⚡ **Workflows** | List of all your workflows — create, edit, activate/deactivate |
| 🔑 **Credentials** | Securely store API keys, OAuth tokens, and service credentials |
| 🧪 **Evaluations** | Test and benchmark your AI-powered workflow outputs |
| 📐 **Templates** | Browse pre-built workflow templates from the n8n community |
| 🔤 **Variables** | Define global variables reusable across all workflows |
| 📈 **Insights** | Analytics on workflow execution frequency, errors, and performance |

---

## 9. Canvas Editor Tour

The **Canvas** is where you build your automation workflows visually.

### Navigation Path

```
Workflows → Create Workflow → Canvas Editor opens
```

### Key Areas in the Editor

| Area | Purpose |
|---|---|
| **Canvas (main area)** | Drag, drop, and connect nodes to build your flow |
| **Top toolbar** | Save, execute, activate/deactivate, workflow settings |
| **Node panel (left)** | Browse and add nodes (press `N` to open) |
| **Node settings (right)** | Configure the selected node's parameters |
| **Execution log (bottom)** | View live run output and debug errors |

> 💡 **Best practice:** Always name your workflow descriptively before saving — it makes it much easier to find later.

---

## 10. n8n Node Tour

Nodes are the **building blocks** of every workflow. Each node represents a single action, trigger, or transformation.

### Opening the Nodes Panel

- Click the **+** button on the canvas, **or**
- Press the keyboard shortcut: **`N`** (Mac & Windows)

### Node Categories

| Category | Examples |
|---|---|
| **Triggers** | Webhook, Schedule, Email Trigger, Form |
| **Actions** | HTTP Request, Send Email, Slack, Google Sheets |
| **AI / LangChain** | AI Agent, OpenAI, Chat Models, Vector Stores |
| **Data** | Code, Set, Merge, Filter, Split In Batches |
| **Flow** | IF, Switch, Wait, Loop Over Items |
| **Credentials** | OAuth2, API Key, Basic Auth |

> 💡 **Shortcut (Mac):** Press `N` anywhere on the canvas to instantly open the node search panel.

---

## 11. Sticky Notes & Docs

Good documentation inside your workflows is a professional habit that saves hours of debugging later.

### 📝 Sticky Notes

Use the **Sticky Note** node to annotate your workflows directly on the canvas.

**Best practices:**
- Add a sticky note at the **start** of every workflow explaining its purpose
- Document **inputs and outputs** expected at each major step
- Note any **credentials** or **environment variables** the workflow depends on
- Flag **known limitations** or **TODO** items for future improvement

### 📖 Node Documentation

Every n8n node has built-in documentation:

1. Click any node to open its settings panel
2. Look for the **"Docs"** link at the top or bottom of the panel
3. This opens the official n8n documentation for that specific node

> 💡 **Tip:** Always check the Docs tab when using a node for the first time — it shows available parameters, authentication methods, and real examples.

---

## 12. Keyboard Shortcuts

Master these shortcuts to dramatically speed up your workflow building on the n8n canvas.

### Canvas Shortcuts

| Shortcut | Action |
|---|---|
| `N` | Open nodes panel |
| `Cmd + O` | Open workflow window |
| `Cmd + S` | Save current workflow |
| `D` | Activate / Deactivate selected workflow |
| `Space` | Rename selected node title |

### Additional Useful Shortcuts

| Shortcut | Action |
|---|---|
| `Cmd + Z` | Undo last action |
| `Cmd + Shift + Z` | Redo |
| `Delete` / `Backspace` | Delete selected node |
| `Cmd + A` | Select all nodes |
| `Cmd + C` / `Cmd + V` | Copy / Paste nodes |
| `Scroll wheel` | Zoom in/out on canvas |
| `Click + Drag (canvas)` | Pan around the workflow |

> 💡 **Pro tip:** Mastering `N` (node panel) and `Cmd + S` (save) alone will make your canvas sessions noticeably faster.

---

## 🗺️ Learning Roadmap

```
Week 1 ── Understand Automation vs AI Automation
        └── Install n8n locally
        └── Explore the canvas and add your first node

Week 2 ── Build a basic scheduled workflow
        └── Connect to an API using HTTP Request node
        └── Try a pre-built template

Week 3 ── Self-host on Hostinger VPS
        └── Secure credentials
        └── Build an ETL pipeline

Week 4 ── Add AI nodes (LangChain/OpenAI)
        └── Create a full AI Automation workflow
        └── Document everything with Sticky Notes
```

---

## 📚 Resources

| Resource | Link |
|---|---|
| n8n Official Docs | [docs.n8n.io](https://docs.n8n.io) |
| n8n Community Forum | [community.n8n.io](https://community.n8n.io) |
| Workflow Templates | [n8n.io/workflows](https://n8n.io/workflows) |
| Hostinger VPS | [hostinger.com](https://hostinger.com) |
| Node.js Download | [nodejs.org](https://nodejs.org) |

---

## 🏷️ Tags

`n8n` `automation` `ai-automation` `workflow` `no-code` `low-code` `langchain` `etl` `self-host` `vps` `hostinger` `nodejs` `open-source`

---

*Last updated: 2024 · Built with ❤️ using n8n*
