# ShadowAgent Prototype

A runnable, browser-based interactive prototype for the **Zero-Trust Endpoint Firewall & Shadow AI Governance System for Autonomous Agents**.

## Run it
1. Extract `ShadowAgent-Prototype.zip`.
2. Open the `ShadowAgent-Prototype` folder.
3. Double-click `index.html` (or open it in Chrome, Edge, Firefox, or Safari).
4. No installation, server, API key, or internet connection is required.

## What you can demonstrate
- **Overview:** security dashboard, agent inventory snapshot, status cards, activity feed.
- **Agent Discovery:** simulated endpoint inventory scan, approved/unverified process list, review workflow.
- **Taint Firewall:** CLEAN → TAINTED session state, sensitive-action evaluation, block/approval decisions.
- **Attack Lab:** step-by-step poisoned-document / indirect prompt-injection scenario.
- **Security Logs:** filter events and export the audit log as CSV.
- **Policies:** explainable deterministic rules and human approval queue.

## Suggested 2-minute demo
1. Start on Overview and explain agent discovery + runtime protection.
2. Open Agent Discovery and run a scan; review an unverified process.
3. Open Attack Lab and run the poisoned-document simulation.
4. Go to Taint Firewall. Try **Read local secret** (blocked) and **External HTTP POST** (held for approval).
5. Open Security Logs and export the audit trail.
6. Reset the session to CLEAN if you want to repeat the demo.

## Important implementation boundary
This is a **front-end prototype / interactive simulation**, not a production security agent:
- Agent inventory is sample data. A browser page cannot inspect operating-system processes.
- The attack scenario is scripted. It does not parse or inspect actual PDFs/webpages.
- Sensitive actions are simulated; no local files are read, no shell commands are run, and no network/email exfiltration occurs.
- The policy logic is implemented in the browser for demonstration. Real enforcement requires a trusted backend/tool-execution gateway that intercepts every agent tool call, plus an endpoint component for process telemetry.
- Pattern scanning alone cannot reliably detect all prompt injection. The security boundary must be the enforcement gateway, not a content detector alone.

## Suggested next engineering milestone
Replace the sample inventory with a local endpoint collector, then connect the UI to a FastAPI service that owns session state and enforces policies before MCP/JSON-RPC tool execution.
