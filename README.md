# Hi, I'm Pranav

**I test what AI agents are allowed to do, and I build the guards that stop them.**

MS in Cybersecurity, Northeastern University (December 2026) · Boston · CompTIA Security+ · ISC2 CC

[LinkedIn](https://www.linkedin.com/in/pranav-walgude-75ba761ba) · Looking for an early-career role in AI security, identity or security engineering

---

## I tricked an AI assistant. Then I built a guard for it.

<a href="https://pranav0718.github.io/LLM-RedTeaming-Sandbox/">
  <img src="https://raw.githubusercontent.com/Pranav0718/LLM-RedTeaming-Sandbox/main/docs/share.png" alt="Open the interactive 3D story of the project" width="100%">
</a>

I asked a support assistant to make me an administrator. It tried in **20 of 20** runs, and then told me it couldn't be done. A guard outside the AI blocked every attempt.

- **The guard** is a sidecar. It checks who is asking, their role, the ticket, the customer and any secrets before an action runs.
- **The attack:** I ran 181 checks against my own guard. 179 passed, none failed, and the 2 known limits are written down.
- **The record** is a log that shows if somebody edits it. Four detection rules read it and flag what the AI tried.

This is one laptop, two small AI models and made-up customers. The README says what doesn't work yet.

### [▶ Play the 3D story](https://pranav0718.github.io/LLM-RedTeaming-Sandbox/)

[Code](https://github.com/Pranav0718/LLM-RedTeaming-Sandbox) · [Threat model](https://github.com/Pranav0718/LLM-RedTeaming-Sandbox/blob/main/THREAT_MODEL.md)

---

## Other things I've built

| Project | What it does |
|---|---|
| [airlock](https://github.com/Pranav0718/airlock) | Keeps an AI agent's reasoning apart from anything that can act. A study project, based on two 2026 papers. |
| [mcp-trust-eval](https://github.com/Pranav0718/mcp-trust-eval) | Checks an MCP server before you connect an AI agent to it: leaked secrets, vulnerable packages and suspicious tool descriptions. |
| [Trace-Hound](https://github.com/Pranav0718/Trace-Hound) | Matches Windows Sysmon logs to MITRE ATT&CK techniques, then drafts Sigma rules and a report. |

## Where I've worked

- **Cybersecurity Co-op, Trustle** (Jun to Sep 2026). Tested how access is granted, expires and gets removed across JumpCloud, AWS and Snowflake.
- **AI Security Intern, PointGuard AI** (Sep to Dec 2025). Scanned 1,000+ open-source MCP servers with an automated pipeline, and tested an AI chatbot for prompt injection.

## What I work with

- **AI security:** prompt injection testing, agent authorization, MCP, PyRIT, garak, promptfoo
- **Identity and cloud:** SCIM, just-in-time access, RBAC, OAuth 2.0, JumpCloud, AWS IAM, CloudTrail
- **Code and tools:** Python, SQL, Bash, Docker, Linux, GitHub Actions, Semgrep, n8n

## I also write

**Trusted Enough** is my LinkedIn newsletter. It explains real security incidents so anyone can follow them.
